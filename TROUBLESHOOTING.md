# Notificador — Troubleshooting / Runbook

Serviço de notificações de audiências e perícias. Este documento registra os
modos de falha já observados em produção e o procedimento exato de recuperação,
para que o problema não precise ser rediagnosticado do zero cada vez que
acontecer.

## Arquitetura relevante

- **Onde roda:** EC2 `servidor` (`i-02bba0ce13b0892fe`), via `systemd` →
  `notificator.service`. Node em produção na porta `8080`.
  (Atenção: **não** roda no `big-server` — esse hospeda Chatwoot/n8n/Evolution1/Metabase.)
- **Código:** `/home/ec2-user/notificator/`; `.env` em
  `/home/ec2-user/notificator/.env`.
- **Repositório:** `Iboti1207/notificator-audiencia-pericia` (GitHub).
- **Fonte de dados:** Office/Judice (scraping das agendas).
- **Envio:** API Evolution (WhatsApp), instância configurada no `.env`.
- **Acesso ao servidor:** AWS SSM Session Manager (sem SSH):
  `https://sa-east-1.console.aws.amazon.com/systems-manager/session-manager/i-02bba0ce13b0892fe?region=sa-east-1`

O ciclo é disparado por `POST /notifications/fetcher/fetchAndSend` (o mesmo
endpoint que o cron chama): login no Judice → scraping das agendas → grava
notificações novas no banco → para cada uma, `sendText` na Evolution.

---

## Sintoma comum: "o robô zerou os envios"

Nenhuma mensagem sai, sem erro visível para o usuário. Já teve **duas causas
raiz diferentes** — confira as duas.

### Causa 1 — Judice mudou o HTML/CSS (detecção `isActive` quebrada)

**O que aconteceu:** a detecção de compromisso ativo lia a **classe/cor do
calendário** (a classe "green"). O Office/Judice reformulou o front-end e essa
classe deixou de existir, então o robô passou a interpretar tudo como inativo e
parou de enviar.

**Correção aplicada (commit `b7e93c3`, release `v1.0.19`, 07/jul/2026):**
a detecção passou a usar o **tipo da audiência** em vez da cor do calendário —
lógica baseada em texto (`!normalized.includes("cancelad")`), que não depende de
classe CSS. Isso já está no `master`.

**Lição:** scraping baseado em classe CSS é frágil e quebra silenciosamente
quando o site de origem muda o front-end. Preferir detecção por texto ou por
atributo de dado (`data-*`), não por classe de estilo.

**Como reconhecer nos logs:** o robô roda, consulta o Judice, mas cria 0
notificações mesmo havendo compromissos reais na agenda.

### Causa 2 — Número migrou de instância Evolution (`.env` desatualizado)

**O que aconteceu (a mais recente):** o número deslogou da Evolution1 e foi
reconectado, às pressas, na **Evolution2**. O `.env` do notificator continuou
apontando para a Evolution1 e para a instância antiga, então o robô seguia
batendo numa instância onde o número **não estava mais conectado** — resultado:
`onWhatsApp` não resolvia o número e os envios zeravam de novo.

**Estado do `.env` que causou a falha:**

```
WHATSAPP_SERVICE_URL=https://evolution.ibotiadvogados.com.br   # Evolution1 (errado)
WHATSAPP_INSTANCE_ID=3972-bot                                  # instância antiga
WHATSAPP_INSTANCE_TOKEN=0AF9071F...                            # token antigo
```

**Correção aplicada — editar o `.env` no `servidor` e reiniciar o serviço:**

```bash
# backup + troca das 3 variáveis + restart + verificação
sudo cp /home/ec2-user/notificator/.env /home/ec2-user/notificator/.env.bak.$(date +%Y%m%d_%H%M%S) && \
sudo sed -i \
  -e 's|^WHATSAPP_SERVICE_URL=.*|WHATSAPP_SERVICE_URL="https://evolution2.ibotiadvogados.com.br"|' \
  -e 's|^WHATSAPP_INSTANCE_ID=.*|WHATSAPP_INSTANCE_ID="bot-3672"|' \
  -e 's|^WHATSAPP_INSTANCE_TOKEN=.*|WHATSAPP_INSTANCE_TOKEN="<TOKEN_DA_INSTANCIA_ATUAL>"|' \
  /home/ec2-user/notificator/.env && \
sudo grep -E "^WHATSAPP_" /home/ec2-user/notificator/.env && \
sudo systemctl restart notificator.service && \
sleep 2 && \
sudo systemctl status notificator.service --no-pager | head -15
```

> Os valores usados no incidente de jul/2026 foram
> `WHATSAPP_INSTANCE_ID="bot-3672"` e o token da instância `bot-3672` na
> Evolution2. Ao migrar de novo, pegue os valores atuais no Evolution Manager
> da instância onde o número **está de fato conectado** (`state: open`).

**Rollback (se algo quebrar):**

```bash
sudo cp /home/ec2-user/notificator/.env.bak.<TIMESTAMP> /home/ec2-user/notificator/.env && \
sudo systemctl restart notificator.service
```

**Lição:** `docker restart` / `systemctl restart` sozinho **não** conserta isso —
o problema é a config apontando para a instância errada. Sempre que um número
migrar de instância/servidor Evolution, o `.env` do notificator **precisa** ser
atualizado (URL + instance id + token) e o serviço reiniciado. Um restart sem
trocar o `.env` mantém a versão antiga rodando.

---

## Onde pegar os valores da instância Evolution correta

No Evolution Manager (`https://evolution2.ibotiadvogados.com.br/manager/`), na
instância conectada ao número:

- `WHATSAPP_INSTANCE_ID` → **nome** da instância (ex.: `bot-3672`), não o UUID.
  Se os logs acusarem `instance not found`, troque pelo UUID da instância.
- `WHATSAPP_INSTANCE_TOKEN` → o hash exibido abaixo do nome.
- `WHATSAPP_SERVICE_URL` → base URL do Evolution onde o número está
  (ex.: `https://evolution2.ibotiadvogados.com.br`).
- Confirme `state: open` e o `ownerJid` batendo com o número esperado.

---

## Verificar se está saudável

Rodar o ciclo manualmente (é o mesmo que o cron dispara — **envia mensagens de
verdade** se houver compromisso agendado):

```bash
curl -sS -X POST -w "\nHTTP %{http_code} | %{time_total}s\n" \
  http://localhost:8080/notifications/fetcher/fetchAndSend
sudo journalctl -u notificator.service --since "2 minutes ago" --no-pager | tail -80
```

Sinais de sucesso nos logs:

```
N new movimentations created
Sending notification <id>...
Searching for number (48)98458-6875
Number (48)98458-6875 jid: 554884586875@s.whatsapp.net
Notification <id> sent!
```

O `jid` só aparece se o `onWhatsApp` da Evolution respondeu — ou seja, é a prova
de que a instância configurada está certa. Cruze com o contador **Messages** da
instância no Evolution Manager (deve sair de 0).

Checagem passiva no dia seguinte:

```bash
sudo journalctl -u notificator.service --since today --no-pager | grep -E "(sent!|error)" | tail -30
```

---

## Bugs de robustez conhecidos (não bloqueiam envio)

Apareceram ao recuperar backlog de dias parados; capturados por
`Promise.allSettled`, não fatais, mas propagam um `HTTP 500` no fim do
`fetchAndSend`:

1. **`ZodError` em `JudiceService.extractLawsuitInfo`** (`path: partes,
   message: Required`): um processo cujo HTML veio sem o campo `partes`. Caso
   não previsto no scraping.
2. **`TypeError: Cannot read properties of null (reading 'id')` em
   `fetchAndSendNotifications`**: ao criar o reminder (AWS EventBridge Scheduler)
   para uma movimentação de tipo `conciliacao` (que é pulada e retorna `null`),
   o código acessa `.id` sem checar. Falta um `if (notification)` antes.

Recomendação: abrir issue para tornar esses dois pontos tolerantes a falha.

---

## Pendências relacionadas

- **Rotação de credenciais do RDS:** o `DB_PASS` do notificator usa a mesma
  senha do RDS (`user iboti`) exposta em jun/2026. Rotacionar e propagar para
  todos os `.env` (Evolution1/2, Chatwoot, n8n, notificator).
```