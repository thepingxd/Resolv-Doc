# 05 — API Resolv Chat: resumo operacional

Baseado na documentação local `/home/victor/Downloads/documentacao_apis_resolv_chat.md` e no uso atual do projeto iSantoAndré.

## 1. Pré-requisitos da API

Para usar a API externa:

1. Ter conexão cadastrada na Resolv Chat.
2. Definir token na conexão.
3. Ativar API Externa em configurações/plano.
4. Alguns recursos podem exigir liberação do suporte Resolv.
5. APIs de botões exigem recurso Botões ativado.
6. Conexão Oficial respeita janela de atendimento Meta e templates aprovados.

## 2. Base URL

A documentação pública cita:

```txt
https://api.resolv.chat
```

No projeto iSantoAndré foi confirmado uso operacional de:

```txt
https://mazapi.resolv.chat
```

Regra prática deste ambiente: usar `mazapi.resolv.chat`, pois já foi testado e está configurado no `.env` do MCP.

## 3. Headers

Padrão documentado:

```http
Content-Type: application/json
Authorization: Bearer <TOKEN_DA_CONEXAO>
```

No client local do projeto iSantoAndré, o header foi implementado como `Authorization: <TOKEN>` sem prefixo `Bearer`, com comentário indicando confirmação por payload real da Resolv. Validar esse detalhe por endpoint antes de padronizar para produção.

## 4. Formato de telefone

Campos como `number`/`phone` usam:

```txt
DDI + DDD + número, somente números
```

Exemplo Brasil/São Paulo:

```txt
5511956622626
```

Grupos PRO podem usar sufixo:

```txt
120363176602447147@g.us
```

## 5. Ticket ID vs protocolo

A documentação diferencia:

```txt
João da Silva (52) | #25678
```

- `ticketId` = `52`, ID interno usado por endpoints.
- Protocolo = `25678`, identificador operacional/público.

Para integrações, usar `ticketId` quando o endpoint pedir ticket e protocolo só quando pedir explicitamente `protocol`.

## 6. Campos recorrentes

| Campo | Uso |
|---|---|
| `number` | Número do contato ou ID do grupo. |
| `openTicket` | `0` não abre ticket; `1` abre ticket. |
| `queueId` | ID da fila, normalmente obrigatório quando `openTicket = 1`. |
| `ticketId` | ID interno do ticket. |
| `contactId` | ID interno do contato. |
| `userId` | ID interno do operador/usuário. |
| `body` | Texto/corpo da mensagem ou conteúdo principal. |
| `caption` | Legenda de mídia. |
| `fileName` | Nome de arquivo enviado. |
| `type` | Tipo de mídia/interativo: image, audio, video, document, list, button etc. |

## 7. Tags de API/conexão

### TODAS

Endpoints administrativos/operacionais independentes do tipo de conexão, com token válido. Exemplos: tickets, contatos, tags, filas, equipe, CRM, tarefas e mensagens internas.

### PRO

Endpoints para conexão PRO/WhatsMeow. Muitas rotas incluem `whatsmeow` ou sufixo `PRO`.

### Oficial

WhatsApp API Oficial/Meta. Mensagens livres dependem da janela de 24h; fora dela, usar templates aprovados.

### Básica / Baileys

Conexões não oficiais ou recursos de botões, conforme plano/liberação.

### WebChat

Mensagens/arquivos para widget WebChat.

### Oficial Hub

Templates e mensagens oficiais via hub.

## 8. Endpoints importantes citados/observados

### Mensagem interna

```txt
POST /api/messages/internal/send
```

Payload:

```json
{
  "ticketId": "33461",
  "body": "Lead precisa de retorno no pedido"
}
```

Uso: inserir comentário/mensagem interna no ticket.

### Iniciar FlowBuilder

```txt
POST /api/messages/flowbuilderStart
```

Payload:

```json
{
  "number": "5511956622626",
  "queueId": "3"
}
```

Uso: inicia fluxo nativo para número/fila e coloca ticket no fluxo.

### Iniciar Typebot

```txt
POST /api/messages/typebotStart
```

Payload:

```json
{
  "number": "5511956622626",
  "queueId": "50"
}
```

Uso: integra bot externo Typebot.

### Envio API Oficial usado pelo MCP iSantoAndré

```txt
POST /api/messages/sendOfficialData
```

Payload:

```json
{
  "number": "5511912345678",
  "text": "Mensagem"
}
```

Uso no projeto: responder WhatsApp Oficial dentro da janela de atendimento.

Cuidados:

- Não usar para teste até autorização final.
- Fora da janela, endpoint pode falhar e exigir template.
- Resposta bruta da Resolv pode conter PII/config sensível; client local sanitiza para campos mínimos.

### Envio simples/fallback

```txt
POST /api/messages/sendSimple?CC=55
```

Payload:

```json
{
  "number": "5511912345678",
  "body": "Mensagem"
}
```

Uso: fallback universal conforme conexão/plano.

### Consultar protocolo/ticket

No projeto iSantoAndré foi documentado:

```txt
POST /api/tickets/getproto
```

Payload:

```json
{
  "ticketId": "..."
}
```

Uso: resolver protocolo/ticket pela API.

## 9. Integração com webhooks

Pontos essenciais para integrar a Resolv com um receiver externo:

1. Receber payload bruto da Resolv em endpoint próprio.
2. Validar segredo/HMAC/header antes de processar.
3. Normalizar para contrato mínimo:
   - `event_type`
   - `message_id`
   - `ticket_id`
   - `contact_id`
   - `number`
   - `name`
   - `text`
   - `from_me`
4. Deduplicar eventos por WAMID quando existir; fallback por ticket/contact/number/text/from_me em janela curta.
5. Ignorar eventos `from_me=true`, texto vazio e textos operacionais como `SAIR`.
6. Encaminhar para o agente/MCP apenas evento mínimo, nunca payload cru inteiro.
7. Responder via endpoint correto conforme conexão (Oficial usa `sendOfficialData`).

## 10. Teste final recomendado para API

Quando Victor liberar o teste final:

1. Escolher número de teste controlado.
2. Confirmar conexão e fila alvo.
3. Enviar uma mensagem inbound pelo WhatsApp real.
4. Validar recepção no painel `/tickets`.
5. Validar evento no receiver/MCP.
6. Responder via `sendOfficialData`.
7. Verificar mensagem `fromMe=true` no ticket e no WhatsApp.
8. Confirmar que não houve duplicidade.
9. Registrar status, IDs e latência sem imprimir payload bruto.

## 11. Segurança

- Tokens de conexão, OpenAI, Pixel e storage são segredos.
- Webhooks devem ter autenticação e idempotência.
- Payloads podem conter PII; armazenar mínimo necessário.
- Backups e exports CSV devem ser tratados como dados sensíveis.
- Mensagens automáticas/flows devem ser testados em contatos controlados antes de produção.
