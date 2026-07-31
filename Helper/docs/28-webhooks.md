# Webhooks

Fonte: `https://help.resolv.chat/principal/webhooks/`

Artigos encontrados: **8**

## Índice

- [Webhooks](#webhooks) — `https://help.resolv.chat/principal/webhooks/`
- [Arquivos no Webhook](#arquivos-no-webhook) — `https://help.resolv.chat/principal/webhooks/arquivos-no-webhook/`
- [FAQ Webhook](#faq-webhook) — `https://help.resolv.chat/principal/webhooks/faq-webhook/`
- [Webhook da Conexão](#webhook-da-conexao) — `https://help.resolv.chat/principal/webhooks/webhooks-da-conexao/`
- [Webhook de Filas](#webhook-de-filas) — `https://help.resolv.chat/principal/webhooks/webhook-de-filas/`
- [Webhook Eventos](#webhook-eventos) — `https://help.resolv.chat/principal/webhooks/webhook-eventos/`
- [Webhook Triggers](#webhook-triggers) — `https://help.resolv.chat/principal/webhooks/webhook-triggers/`
- [Webhook x API](#webhook-x-api) — `https://help.resolv.chat/principal/webhooks/webhook-x-api/`

## Webhooks

- URL: `https://help.resolv.chat/principal/webhooks/`
- Breadcrumb: `Principal > Webhooks`
- ID: `18431`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

Webhooks Envio de Sinais para diferentes Eventos Um evento em um sistema ativa uma ação em outro Webhook é uma maneira de um sistema enviar informações automaticamente para outro sistema sempre que algo importante acontece. ✅ Nossa plataforma oferece diversos webhooks que disparam conforme um evento interno, como envios de mensagens, mudanças de status, tags, […]

### Conteúdo extraído

Webhooks
Envio de Sinais para diferentes Eventos
Um evento em um sistema ativa uma ação em outro
Webhook é uma maneira de um sistema enviar informações automaticamente para outro sistema sempre que algo importante acontece.
✅ Nossa plataforma oferece diversos webhooks que disparam conforme um evento interno, como envios de mensagens, mudanças de status, tags, etc permitindo integrações com outras aplicações.
✅ Também temos os Webhook Triggers, que são os endpoints receptivos de Webhooks externos. Assim, é possível iniciar um fluxo de conversa quando uma aplicação externa envia um sinal para nosso sistema, como por exemplo uma notificação de um sistema de pagamento, cadastro de lead no site, e outros.

## Arquivos no Webhook

- URL: `https://help.resolv.chat/principal/webhooks/arquivos-no-webhook/`
- Breadcrumb: `Principal > Webhooks > Arquivos no Webhook`
- ID: `21801`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

O recebimento de áudio, imagem ou arquivo no WhatsApp possui uma particularidade: ele gera dois webhooks seguidos. É o segundo webhook recebido que contém as informações sobre o arquivo, para seguir os passos abaixo: Como resgatar o arquivo na biblioteca Oficial Através do método GET sendo a url o campo body.mensagem.mediaUrl Como resgatar o arquivo […]

### Conteúdo extraído

O recebimento de áudio, imagem ou arquivo no WhatsApp possui uma particularidade: ele gera dois webhooks seguidos.
É o segundo webhook recebido que contém as informações sobre o arquivo, para seguir os passos abaixo:
Como resgatar o arquivo na biblioteca Oficial
Através do método GET sendo a url o campo body.mensagem.mediaUrl
Como resgatar o arquivo na biblioteca Pro
É necessário converter o arquivo de áudio recebido em formato base64 para um arquivo real, localizado em body.mensagem[0].mediaData[0].buffer
Sugestão para nome do arquivo o código:
{{$json.body.mensagem[0].mediaData[0].originalname.replace("oga", "ogg")}}
MIME TYPE:
{{$json.body.mensagem[0].mediaData[0].mimetype}}
Como resgatar o arquivo na biblioteca Básica
Através do método GET a url do arquivo é formada utilizando o body.backendURL/body.mediaFolder/body.mediaName

## FAQ Webhook

- URL: `https://help.resolv.chat/principal/webhooks/faq-webhook/`
- Breadcrumb: `Principal > Webhooks > FAQ Webhook`
- ID: `29829`
- Modificado: `2026-07-06T15:30:10`

### Conteúdo extraído

_Sem conteúdo textual extraído; artigo pode ser índice/categoria ou depender de embeds._

## Webhook da Conexão

- URL: `https://help.resolv.chat/principal/webhooks/webhooks-da-conexao/`
- Breadcrumb: `Principal > Webhooks > Webhook da Conexão`
- ID: `18433`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

O Webhook de Conexão envia notificações com dados sempre que ocorrem eventos como receber ou enviar mensagens, alterar tags ou status do ticket. Configure seu sistema receptor para receber essas notificações via POST, adicionando a URL de destino no menu de configurações do webhook. Diferentes tipos de dados são enviados dependendo da ação realizada.

### Conteúdo extraído

Nosso Webhook de Conexão envia uma notificação com dados toda vez que essa CONEXÃO :
✅ receber uma mensagem
✅ enviar uma mensagem
✅ alterar uma tag no ticket
✅ alterar o status do ticket (abrir ou fechar)
Sempre que um desses eventos ocorre, nosso webhook envia um payload (dados) para o seu endpoint (URL), notificando automaticamente o sistema receptor.
Como configurar o Endpoint (URL) do sistema receptor
Configure seu receptor para receber nossas notificações no método POST .
Copie a URL de destino (do seu sistema receptor).
Acesse em nosso sistema, o menu
Conexões Editar Conexão
e no campo
Webhook
adicione a URL copiada.
📌 Pronto.
Visualize agora as notificações de nossos webhooks chegando em seu enpoint.
Payload Enviado
Um payload diferente é enviado conforme cada tipo de ação. Veja abaixo:
1. Mensagens
{
"body": {
"filaescolhida": "Dep. Entregas",
"filaescolhidaid": 5,
"mensagem": "Mensagem de teste",
"sender": "5511999999999",
"chamadoId": 15321,
"acao": "start",
"name": "José Cliente", // se recebida = nome do cliente | se enviada = cel do cliente (5511999999999)
"companyId": 8,
"defaultWhatsapp_x": 27,
"fromMe": false, // se recebida = false | se enviada = true
"queueId": 5,
"isGroup": false,
"ticketData": {
"id": 15321,
"status": "open",
"unreadMessages": 0,
"lastMessage": "Mensagem anterior ao de teste", // se recebida = mensagem anterior | se enviada = mensagem atual
"protocolo": "54212",
"typebot_sessionId": null,
"typebot_status": null,
"customA": null,
"lastFlowId": null,
"repeatCount": 0,
"fromAds": 24,
"customB": null,
"nextFlowId": null,
"isGroup": false,
"userId": 71,
"contactId": 16991,
"whatsappId": 27,
"queueId": 5,
"chatbot": false,
"isMenu": false,
"variables": null,
"channel": "whatsapp",
"queueOptionId": null,
"companyId": 8,
"uuid": "9165510e-d4b0-1234-8aa4-222cc8b2344a",
"promptId": null,
"createdAt": "2024-12-21T14:06:31.404Z",
"updatedAt": "2025-03-21T17:45:00.575Z",
"contact": {
"id": 16991,
"name": "José Cliente",
"number": "5511999999999",
"email": "",
"profilePicUrl": "https://pps.whatsapp.net/v/t61.24694-24/3653963772_n.jpg?stp=dst-jpg_s96x96_tt6&ccb=11-4&oh=01_Q5AaIWagepE1pi1UEjOTUa4Mf9hyz3bicAoUUMmu068SRl93&oe=67E90699&_nc_sid=5e03e0&_nc_cat=111",
"acceptAudioMessage": true,
"active": true,
"disableBot": false,
"extraInfo": []
},
"user": {
"id": 71,
"name": "João Atendimento",
"restricted": false,
"away": false,
"ausencia": null,
"sigame": false,
"number": "5511987654321"
},
"queue":
{
"id": 5,
"name": "Dep. Entregas",
"color": "#f44e3b",
"typeboturl": "",
"typebotname": "",
"typebotexpire": 5000,
"typebotwait": 1500,
"flowiseKey": "",
"flowiseUrl": "",
"promptId": null,
"invalidMessage": "",
"flowId": null,
"zaiaToken": "",
"zaiaAgent": null,
"isTranscribe": false,
"difyToken": null,
"difyURL": null,
"webhookQueueURL": null,
"prompt": null
},
"whatsapp": {
"name": "Atendimento",
"webhook": "https://go.dominio.com.br/webhook",
"id": 27,
"token": "7ydsa6dahdaksdas9",
"coverImage": null,
"selectedCommentQueueId": null,
"whatsmeowname": null,
"whatsmeowtoken": null,
"whatsmeowurl": null,
"hubtoken": null,
"channel": "whatsapp",
"status": "CONNECTED",
"ignoreNumbers": ""
},
"tags": [
{
"id": 27,
"name": "Atenção",
"color": "#CD0003",
"TicketTag": {
"ticketId": 52,
"tagId": 27,
"disparei": 0,
"createdAt": "2025-03-24T11:51:41.779Z",
"updatedAt": "2025-03-24T11:51:41.779Z"
}
],
"company": {
"name": "Atendimento - Minha Empresa"
}
},
"backendURL": "https://backend_url.com.br",
"token_origin": "7ydsa6dahdaksdas9",
"msg": {
"key": {
"remoteJid": "5511999999999@s.whatsapp.net",
"fromMe": false,
"id": "3EB46F40017BA9"
},
"message": {
"extendedTextMessage": {
"text": "Mensagem de teste"
}
"messageTimestamp": "1742906049",
"status": "PENDING"
}
},
"webhookUrl": "https://go.dominio.com.br/webhook",
"executionMode": "production"
}
Temos alguns tipos de mensagens em “ body > msg > message”
São eles:
conversation (via celular)
extendedTextMessage (via Web)
audioMessage
imageMessage
videoMessage
documentMessage
reactionMessage
stickerMessage
contactMessage
locationMessage
2. Tags
{
"body": {
"action": "tag-sync",
"tags": {
"ticketId": 15321,
"tags": [
{
"id": 71,
"name": "particular",
"color": "#E1A903",
"kanban": 0,
"prioridade": 0,
"automation": 0,
"flowsId": 0,
"conversao": null,
"tagType": "Atendimento",
"companyId": 8,
"createdAt": "2025-03-15T18:56:21.655Z",
"updatedAt": "2025-03-15T18:56:21.655Z"
}
]
},
"contact": {
"id": 16991,
"name": "José Cliente",
"number": "5511999999999",
"email": "",
"profilePicUrl": "https://pps.whatsapp.net/v/t61.24694-24/44599_56578365129263772_n.jpg?stp=dst-jpg_s96x96_tt6&ccb=11-4&oh=01_Q5AaIdaAniZV10jFWDbcoIOlKodMuWHQeZ4C2DV-gJQxQtFx&oe=67E236D9&_nc_sid=5e03e0&_nc_cat=111",
"acceptAudioMessage": true,
"active": true,
"disableBot": false,
"extraInfo": []
},
"connection_token": "7ydsa6dahdaksdas9",
"apiUrl": "https://backend_url.com.br
},
"webhookUrl": "https://go.dominio.com.br/webhook",
"executionMode": "production"
}
3. Abrir ou Fechar Ticket
{
"body": {
"sender": "5511999999999",
"chamadoId": 20956,
"acao": "open", // closed = se for encerramento de ticket
"companyId": 1,
"defaultWhatsapp_x": 1,
"queueId": 16,
"isGroup": false,
"backendURL": "https://backend_url.com.br",
"ticketData": {
"id": 20956,
"status": "pending",
"unreadMessages": 1,
"lastMessage": "olá, tudo bem?",
"protocolo": "29924",
"typebot_sessionId": null,
"typebot_status": null,
"customA": null,
"lastFlowId": "SXG8YYNS5OWesf2oFYvLB89K2ETTeY",
"repeatCount": 0,
"fromAds": 24,
"customB": null,
"nextFlowId": null,
"isGroup": false,
"userId": null,
"contactId": 21019,
"whatsappId": 1,
"queueId": 16,
"chatbot": false,
"isMenu": false,
"variables": null,
"channel": "whatsapp",
"queueOptionId": null,
"companyId": 1,
"uuid": "872b49d0-c009-1234-b640-1c558b69d5bd",
"promptId": null,
"createdAt": "2025-03-25T15:41:55.115Z",
"updatedAt": "2025-03-25T18:43:47.366Z",
"contact": {
"id": 16991,
"name": "José Cliente",
"number": "5511999999999",
"email": "",
"profilePicUrl": "https://pps.whatsapp.net/v/t61.24694-24/3653963772_n.jpg?stp=dst-jpg_s96x96_tt6&ccb=11-4&oh=01_Q5AaIWagepE1pi1UEjOTUa4Mf9hyz3bicAoUUMmu068SRl93&oe=67E90699&_nc_sid=5e03e0&_nc_cat=111",
"acceptAudioMessage": true,
"active": true,
"disableBot": false,
"extraInfo": []
},
"user": null, // estará preenchido se estiver em atendimento
"queue": {
"id": 16,
"name": "Dep. Orçamentos",
"color": "#999999",
"typeboturl": "",
"typebotname": "",
"typebotexpire": 5000,
"typebotwait": 1500,
"flowiseKey": "",
"flowiseUrl": "",
"promptId": null,
"invalidMessage": "",
"flowId": null,
"zaiaToken": "",
"zaiaAgent": null,
"isTranscribe": false,
"difyToken": null,
"difyURL": null,
"webhookQueueURL": null,
"prompt": null
},
"whatsapp": {
"name": "Atendimento",
"webhook": "https://go.dominio.com.br/webhook",
"id": 27,
"token": "7ydsa6dahdaksdas9",
"coverImage": null,
"selectedCommentQueueId": null,
"whatsmeowname": null,
"whatsmeowtoken": null,
"whatsmeowurl": null,
"hubtoken": null,
"channel": "whatsapp",
"status": "CONNECTED",
"ignoreNumbers": ""
},
"tags": [],
"company": {
"name": "Atendimento - Minha Empresa"
}
},
"webhookUrl": "https://go.dominio.com.br/webhook",
"executionMode": "production"
}
4. Receber Áudio, Imagem ou Arquivo
O recebimento de áudio, imagem ou arquivo no WhatsApp possui uma particularidade: ele gera dois webhooks seguidos.
O primeiro webhook é parecido com o de “mensagem” porém na propriedade “mensagem” em vez de conter o texto, contém a seguinte informação:
“mensagem” : “Áudio” (se áudio)
“mensagem” : ” ” (se imagem ou vídeo)
“mensagem” : “nome do arquivo” (se PDF)
Na sequência o segundo webhook é recebido, com o seguinte payload:
{
"body": {
"sender": "5511999999999",
"chamadoId": 20956,
"acao": "fila-data",
"companyId": 1,
"defaultWhatsapp_x": 1,
"fromMe": false,
"queueId": 16,
"isGroup": false,
"ticketData": { ... igual de mensagem ... }
"mediaFolder": "public/company1",
"mediaName": "1742984582802.ogg",
"backendURL": "https://backend_url.com.br",
"token_origin": "7ydsa6dahdaksdas9",
"msg": { ... igual de mensagem ... }
},
"webhookUrl": "https://go.dominio.com.br/webhook",
"executionMode": "production"
}

## Webhook de Filas

- URL: `https://help.resolv.chat/principal/webhooks/webhook-de-filas/`
- Breadcrumb: `Principal > Webhooks > Webhook de Filas`
- ID: `18924`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

O Webhook de Filas envia notificações ao receber, enviar mensagens, alterar tags ou status de tickets. Ao configurar o Endpoint do sistema receptor, as notificações são enviadas automaticamente. Diferentes payloads são enviados para cada tipo de ação, como mensagens, tags ou abertura/fechamento de tickets.

### Conteúdo extraído

Nosso Webhook de Filas envia uma notificação com dados toda vez que essa FILA :
✅ receber uma mensagem
✅ enviar uma mensagem
✅ alterar uma tag no ticket
✅ alterar o status do ticket (abrir ou fechar)
Sempre que um desses eventos ocorre em um ticket pertecente a essa fila, nosso webhook envia um payload (dados) para o seu endpoint (URL), notificando automaticamente o sistema receptor.
Importante!
Se o webhook de conexão e o de filas estiverem ativos ao mesmo tempo :
quando o lead não estiver na fila selecionada: somente o webhook de conexão será disparado.
quando o lead estiver na fila selecionada: os dois webhooks serão disparados.
Como configurar o Endpoint (URL) do sistema receptor
Configure seu receptor para receber nossas notificações no método POST .
Copie a URL de destino (do seu sistema receptor).
Acesse em nosso sistema, o menu
Filas & Chatbot Editar Fila
e no campo
Url do Webhook
adicione a URL copiada.
📌 Pronto.
Visualize agora as notificações de nossos webhooks chegando em seu enpoint.
Payload Enviado
Um payload diferente é enviado conforme cada tipo de ação. Veja abaixo:
1. Mensagens
{
"body": {
"filaescolhida": "Dep. Entregas",
"filaescolhidaid": 5,
"mensagem": "Mensagem de teste",
"sender": "5511999999999",
"chamadoId": 15321,
"acao": "start",
"name": "José Cliente", // se recebida = nome do cliente | se enviada = cel do cliente (5511999999999)
"companyId": 8,
"defaultWhatsapp_x": 27,
"fromMe": false, // se recebida = false | se enviada = true
"queueId": 5,
"isGroup": false,
"ticketData": {
"id": 15321,
"status": "open",
"unreadMessages": 0,
"lastMessage": "Mensagem anterior ao de teste", // se recebida = mensagem anterior | se enviada = mensagem atual
"protocolo": "54212",
"typebot_sessionId": null,
"typebot_status": null,
"customA": null,
"lastFlowId": null,
"repeatCount": 0,
"fromAds": 24,
"customB": null,
"nextFlowId": null,
"isGroup": false,
"userId": 71,
"contactId": 16991,
"whatsappId": 27,
"queueId": 5,
"chatbot": false,
"isMenu": false,
"variables": null,
"channel": "whatsapp",
"queueOptionId": null,
"companyId": 8,
"uuid": "9165510e-d4b0-1234-8aa4-222cc8b2344a",
"promptId": null,
"createdAt": "2024-12-21T14:06:31.404Z",
"updatedAt": "2025-03-21T17:45:00.575Z",
"contact": {
"id": 16991,
"name": "José Cliente",
"number": "5511999999999",
"email": "",
"profilePicUrl": "https://pps.whatsapp.net/v/t61.24694-24/3653963772_n.jpg?stp=dst-jpg_s96x96_tt6&ccb=11-4&oh=01_Q5AaIWagepE1pi1UEjOTUa4Mf9hyz3bicAoUUMmu068SRl93&oe=67E90699&_nc_sid=5e03e0&_nc_cat=111",
"acceptAudioMessage": true,
"active": true,
"disableBot": false,
"extraInfo": []
},
"user": {
"id": 71,
"name": "João Atendimento",
"restricted": false,
"away": false,
"ausencia": null,
"sigame": false,
"number": "5511987654321"
},
"queue":
{
"id": 5,
"name": "Dep. Entregas",
"color": "#f44e3b",
"typeboturl": "",
"typebotname": "",
"typebotexpire": 5000,
"typebotwait": 1500,
"flowiseKey": "",
"flowiseUrl": "",
"promptId": null,
"invalidMessage": "",
"flowId": null,
"zaiaToken": "",
"zaiaAgent": null,
"isTranscribe": false,
"difyToken": null,
"difyURL": null,
"webhookQueueURL": null,
"prompt": null
},
"whatsapp": {
"name": "Atendimento",
"webhook": "https://go.dominio.com.br/webhook",
"id": 27,
"token": "7ydsa6dahdaksdas9",
"coverImage": null,
"selectedCommentQueueId": null,
"whatsmeowname": null,
"whatsmeowtoken": null,
"whatsmeowurl": null,
"hubtoken": null,
"channel": "whatsapp",
"status": "CONNECTED",
"ignoreNumbers": ""
},
"tags": [
{
"id": 27,
"name": "Atenção",
"color": "#CD0003",
"TicketTag": {
"ticketId": 52,
"tagId": 27,
"disparei": 0,
"createdAt": "2025-03-24T11:51:41.779Z",
"updatedAt": "2025-03-24T11:51:41.779Z"
}
],
"company": {
"name": "Atendimento - Minha Empresa"
}
},
"backendURL": "https://backend_url.com.br",
"token_origin": "7ydsa6dahdaksdas9",
"msg": {
"key": {
"remoteJid": "5511999999999@s.whatsapp.net",
"fromMe": false,
"id": "3EB46F40017BA9"
},
"message": {
"extendedTextMessage": {
"text": "Mensagem de teste"
}
"messageTimestamp": "1742906049",
"status": "PENDING"
}
},
"webhookUrl": "https://go.dominio.com.br/webhook",
"executionMode": "production"
}
Temos alguns tipos de mensagens em “ body > msg > message”
São eles:
conversation (via celular)
extendedTextMessage (via Web)
audioMessage
imageMessage
videoMessage
documentMessage
reactionMessage
stickerMessage
contactMessage
locationMessage
2. Tags
{
"body": {
"action": "tag-sync",
"tags": {
"ticketId": 15321,
"tags": [
{
"id": 71,
"name": "particular",
"color": "#E1A903",
"kanban": 0,
"prioridade": 0,
"automation": 0,
"flowsId": 0,
"conversao": null,
"tagType": "Atendimento",
"companyId": 8,
"createdAt": "2025-03-15T18:56:21.655Z",
"updatedAt": "2025-03-15T18:56:21.655Z"
}
]
},
"contact": {
"id": 16991,
"name": "José Cliente",
"number": "5511999999999",
"email": "",
"profilePicUrl": "https://pps.whatsapp.net/v/t61.24694-24/44599_56578365129263772_n.jpg?stp=dst-jpg_s96x96_tt6&ccb=11-4&oh=01_Q5AaIdaAniZV10jFWDbcoIOlKodMuWHQeZ4C2DV-gJQxQtFx&oe=67E236D9&_nc_sid=5e03e0&_nc_cat=111",
"acceptAudioMessage": true,
"active": true,
"disableBot": false,
"extraInfo": []
},
"connection_token": "7ydsa6dahdaksdas9",
"apiUrl": "https://backend_url.com.br
},
"webhookUrl": "https://go.dominio.com.br/webhook",
"executionMode": "production"
}
3. Abrir ou Fechar Ticket
{
"body": {
"sender": "5511999999999",
"chamadoId": 20956,
"acao": "open", // closed = se for encerramento de ticket
"companyId": 1,
"defaultWhatsapp_x": 1,
"queueId": 16,
"isGroup": false,
"backendURL": "https://backend_url.com.br",
"ticketData": {
"id": 20956,
"status": "pending",
"unreadMessages": 1,
"lastMessage": "olá, tudo bem?",
"protocolo": "29924",
"typebot_sessionId": null,
"typebot_status": null,
"customA": null,
"lastFlowId": "SXG8YYNS5OWesf2oFYvLB89K2ETTeY",
"repeatCount": 0,
"fromAds": 24,
"customB": null,
"nextFlowId": null,
"isGroup": false,
"userId": null,
"contactId": 21019,
"whatsappId": 1,
"queueId": 16,
"chatbot": false,
"isMenu": false,
"variables": null,
"channel": "whatsapp",
"queueOptionId": null,
"companyId": 1,
"uuid": "872b49d0-c009-1234-b640-1c558b69d5bd",
"promptId": null,
"createdAt": "2025-03-25T15:41:55.115Z",
"updatedAt": "2025-03-25T18:43:47.366Z",
"contact": {
"id": 16991,
"name": "José Cliente",
"number": "5511999999999",
"email": "",
"profilePicUrl": "https://pps.whatsapp.net/v/t61.24694-24/3653963772_n.jpg?stp=dst-jpg_s96x96_tt6&ccb=11-4&oh=01_Q5AaIWagepE1pi1UEjOTUa4Mf9hyz3bicAoUUMmu068SRl93&oe=67E90699&_nc_sid=5e03e0&_nc_cat=111",
"acceptAudioMessage": true,
"active": true,
"disableBot": false,
"extraInfo": []
},
"user": null, // estará preenchido se estiver em atendimento
"queue": {
"id": 16,
"name": "Dep. Orçamentos",
"color": "#999999",
"typeboturl": "",
"typebotname": "",
"typebotexpire": 5000,
"typebotwait": 1500,
"flowiseKey": "",
"flowiseUrl": "",
"promptId": null,
"invalidMessage": "",
"flowId": null,
"zaiaToken": "",
"zaiaAgent": null,
"isTranscribe": false,
"difyToken": null,
"difyURL": null,
"webhookQueueURL": null,
"prompt": null
},
"whatsapp": {
"name": "Atendimento",
"webhook": "https://go.dominio.com.br/webhook",
"id": 27,
"token": "7ydsa6dahdaksdas9",
"coverImage": null,
"selectedCommentQueueId": null,
"whatsmeowname": null,
"whatsmeowtoken": null,
"whatsmeowurl": null,
"hubtoken": null,
"channel": "whatsapp",
"status": "CONNECTED",
"ignoreNumbers": ""
},
"tags": [],
"company": {
"name": "Atendimento - Minha Empresa"
}
},
"webhookUrl": "https://go.dominio.com.br/webhook",
"executionMode": "production"
}
4. Receber Áudio, Imagem ou Arquivo
O recebimento de áudio, imagem ou arquivo no WhatsApp possui uma particularidade: ele gera dois webhooks seguidos.
O primeiro webhook é parecido com o de “mensagem” porém na propriedade “mensagem” em vez de conter o texto, contém a seguinte informação:
“mensagem” : “Áudio” (se áudio)
“mensagem” : ” ” (se imagem ou vídeo)
“mensagem” : “nome do arquivo” (se PDF)
Na sequência o segundo webhook é recebido, com o seguinte payload:
{
"body": {
"sender": "5511999999999",
"chamadoId": 20956,
"acao": "fila-data",
"companyId": 1,
"defaultWhatsapp_x": 1,
"fromMe": false,
"queueId": 16,
"isGroup": false,
"ticketData": { ... igual de mensagem ... }
"mediaFolder": "public/company1",
"mediaName": "1742984582802.ogg",
"backendURL": "https://backend_url.com.br",
"token_origin": "7ydsa6dahdaksdas9",
"msg": { ... igual de mensagem ... }
},
"webhookUrl": "https://go.dominio.com.br/webhook",
"executionMode": "production"
}

## Webhook Eventos

- URL: `https://help.resolv.chat/principal/webhooks/webhook-eventos/`
- Breadcrumb: `Principal > Webhooks > Webhook Eventos`
- ID: `18593`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

A plataforma oferece notificações via Webhooks de Eventos, informando sobre ações como envio de mensagem interna, alteração de tags no ticket, mudança de status do usuário e modificação no CRM. Cada tipo de ação gera um payload específico, garantindo informações relevantes para sua gestão.

### Conteúdo extraído

Imagine você ser notificado todas vez que um evento específico acontece. 🔔
Com a nossa plataforma isso é possível!
Nossos Webhooks de Eventos notificam você sempre que:
✅ enviar uma mensagem interna
✅ alterar uma tag no ticket
✅ alterar o status do usuário
✅ alterar o status do CRM
Payload Enviado
Um payload diferente é enviado conforme cada tipo de ação. Veja abaixo:
1. Envio de Mensagem Interna
{
"body": {
"acao": "send-internal-message",
"messageData": {
"wid": "INT17480218555331gwLoQEL2QL0",
"ticketId": 64,
"body": "Teste de mensagem interna",
"mediaType": "internal",
"fromMe": true,
"read": true,
"ack": 4,
"isForwarded": false,
"messageTimestamp": 1748021855533,
"importando": false
}
},
"webhookUrl": "https://go.dominio.com.br/webhook",
"executionMode": "production"
}
2. Alteração de Tags
{
"body": {
"acao": "tag-sync",
"tagList": [
{
"tagId": 27,
"ticketId": 64
},
{
"tagId": 5,
"ticketId": 64
}
],
"tags": [
{
"id": 27,
"name": "Atenção",
"color": "#CD0003",
"TicketTag": {
"ticketId": 64,
"tagId": 27,
"disparei": 0,
"createdAt": "2025-01-22T19:14:53.901Z",
"updatedAt": "2025-01-22T19:14:53.901Z"
}
},
{
"id": 5,
"name": "Follow Up",
"color": "#A4CCCC",
"kanban": 1,
"prioridade": 2,
"automation": 0,
"flowsId": null,
"conversao": null,
"tagType": "Atendimento",
"companyId": 1,
"createdAt": "2024-08-20T20:55:38.045Z",
"updatedAt": "2024-09-20T09:24:34.988Z"
}
],
"ticket": {
"id": 64,
"status": "open",
"unreadMessages": 0,
"lastMessage": "Olá",
"protocolo": "29092",
"typebot_sessionId": null,
"typebot_status": null,
"customA": null,
"lastFlowId": null,
"repeatCount": 0,
"fromAds": 24,
"customB": null,
"nextFlowId": null,
"isGroup": false,
"userId": 1,
"contactId": 128,
"whatsappId": 1,
"queueId": 16,
"chatbot": false,
"isMenu": false,
"variables": null,
"channel": "whatsapp",
"queueOptionId": null,
"companyId": 1,
"uuid": "705fb38e-f524-4áá98c-a7af-e14c021cafeb",
"promptId": null,
"createdAt": "2024-08-21T20:53:04.945Z",
"updatedAt": "2025-05-23T17:37:35.558Z",
"contact": {
"id": 128,
"name": "José Cliente",
"number": "5511999999999",
"email": "",
"profilePicUrl": "https://pps.whatsapp.net/v/t61.24694-24/312265127_1983643049442739_n.jpg?stp=dst-jpg_s96x96_tt6&ccb=11-4&oh=01_Q5Aa1gGJ4YYfqWviyq19L2I2wSohVwm6QCNQ&oe=683DA3F8&_nc_sid=5e03e0&_nc_cat=108",
"acceptAudioMessage": true,
"active": true,
"disableBot": false,
"extraInfo": []
},
"user": {
"id": 1,
"name": "João Atendimento"
},
"whatsapp": {
"name": "Atendimento",
"webhook": "https://go.dominio.com.br/webhook",
"id": 1,
"token": "7ydsa6dahdaksdas9",
"status": "CONNECTED"
},
"tags": [
{
"id": 27,
"name": "Atenção",
"color": "#CD0003",
"TicketTag": {
"ticketId": 64,
"tagId": 27,
"disparei": 0,
"createdAt": "2025-05-23T17:43:32.964Z",
"updatedAt": "2025-05-23T17:43:32.964Z"
}
},
{
"id": 5,
"name": "Follow Up",
"color": "#A4CCCC",
"TicketTag": {
"ticketId": 64,
"tagId": 5,
"disparei": 0,
"createdAt": "2025-05-23T17:43:32.964Z",
"updatedAt": "2025-05-23T17:43:32.964Z"
}
],
"queue": {
"id": 16,
"name": "Dep. Orçamentos",
"color": "#999999"
},
"company": {
"id": 1,
"name": "AGrafica"
}
},
"addedTags": [
{
"id": 5,
"name": "Follow Up",
"color": "#A4CCCC",
"kanban": 1,
"prioridade": 2,
"automation": 0,
"flowsId": null,
"conversao": null,
"tagType": "Atendimento",
"companyId": 1,
"createdAt": "2024-08-20T20:55:38.045Z",
"updatedAt": "2024-09-20T09:24:34.988Z"
}
],
"removedTags": [],
"backendURL": "https://backend_url.com.br"
},
"webhookUrl": "https://go.dominio.com.br/webhook",
"executionMode": "production"
}
3. Alteração do Status do Usuário
{
"body": {
"acao": "user-status-offline",
"user": {
"id": 1,
"name": "João Atendimento",
"email": "joao.atendente.1234@gmail.com",
"passwordHash": "$2a$08Pa.8WwrUZUnWfbJjwh/KkmzErZ3msNzsAS",
"tokenVersion": 0,
"profile": "admin",
"whatsappId": 1,
"super": false,
"online": false,
"farewellMessage": "",
"rdId": null,
"color": "343784",
"cvId": null,
"cvImob": null,
"perfexId": null,
"ausencia": null,
"carteiraQueueId": null,
"number": "5511987654321",
"startWork": "00:00",
"endWork": "23:59",
"limited": true,
"restricted": false,
"away": false,
"sigame": false,
"randomupdatedAt": null,
"callstatus": "0",
"companyId": 1,
"createdAt": "2024-08-20T12:22:40.024Z",
"updatedAt": "2025-05-23T17:50:00.140Z"
}
},
"webhookUrl": "https://go.dominio.com.br/webhook",
"executionMode": "production"
}
4. Alteração do CRM
{
"body": {
"acao": "create",
"oportunidade": {
"id": 134,
"name": "Oportunidade 23116",
"companyId": 1,
"contactId": 23240,
"ticketId": 23116,
"message": "Lead está bem aquecido, lembrar amanhã",
"etapadofunil": "Proposta",
"produto": "Camisa de Futebol",
"valor": "350",
"free1": "Time São Paulo",
"free2": "Oficial",
"free3": "Número 9",
"free4": "Camisa Principal",
"userId": 1,
"updatedAt": "2025-05-23T21:42:16.165Z",
"createdAt": "2025-05-23T21:42:16.165Z",
"funil": null,
"fonte": null,
"campanha": null,
"datadeida": null,
"datadevolta": null,
"origem": null,
"destino": null
},
"backendURL": "https://backend_url.com.br"
},
"webhookUrl": "https://go.dominio.com.br/webhook",
"executionMode": "production"
}

## Webhook Triggers

- URL: `https://help.resolv.chat/principal/webhooks/webhook-triggers/`
- Breadcrumb: `Principal > Webhooks > Webhook Triggers`
- ID: `18440`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

Com o Webhook Triggers, você pode configurar notificações do sistema externo para iniciar fluxos no Flowbuilder. Basta configurar o endpoint URL em nosso sistema, ajustar o payload do webhook externo e definir as variáveis necessárias. Conecte o webhook ao fluxo desejado e salve as configurações para uso posterior.

### Conteúdo extraído

Com o nosso Webhook Triggers , você pode configurar um webhook de um sistema externo para notificar o nosso sistema quando ocorrer um evento e, assim, iniciar um fluxo no nosso Flowbuilder.
Tudo em 3 passos
algo acontece em um sistema externo: recebimento de um pagamento, entrada de um lead, etc.
sistema externo notifica o nosso sistema: via webhook deles, apontando para um dos nossos endpoints do Webhook Triggers.
inicia um fluxo no Flowbuilder: conforme configurado nesse endpoint do Webhook Trigger
Como configurar o Endpoint (URL) em nosso sistema
Acesse, em nosso sistema, o menu
Webhook | Triggers + Novo Webhook | Triggers
e no campo
Webhook
adicione a URL copiada.
📌 Pronto.
Agora acesse o ícone de “ferramenta” desse Webhook Trigger para configurá-lo.
Copie a URL do seu endpoint
E coloque-a na URL do Webhook do sistema externo.
Ajuste o payload do seu Webhook externo
Para enviar via POST dados em formato JSON, sendo obrigatório o envio de “nome”, “celular” e “email”. Envie campos extras se precisar.
Atualizar Dados no webhook trigger
Faça o webhook externo disparar uma notificação em seu endpoint do Webhook Trigger, e então clique no botão “ Atualizar Dados “.
O payload enviado pelo wehook externo vai aparecer no campo de última requisição que este webhook recebeu.
Agora você consegue …
Setar as Variáveis
Em cada campo defina o valor das variáveis. Elas serão acessadas no fluxo utilizando %celular% , %nome% , %email% , %extra1% …
Defina Fluxo e Conexão
Por fim defina qual fluxo do webhook iniciará quando o webhook trigger receber o sinal. (lembre-se, você deve selecionar a fila que tem o fluxo vinculado )
E escolha qual conexão será remetente nesse fluxo.
📌 Salvar Webhook.
Como usar as Variáveis no fluxo
Utilize %celular% , %nome% , %email% , %extra1%, etc …

## Webhook x API

- URL: `https://help.resolv.chat/principal/webhooks/webhook-x-api/`
- Breadcrumb: `Principal > Webhooks > Webhook x API`
- ID: `18435`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

API e Webhook são comparados, pois ambos facilitam a comunicação entre sistemas. Uma API requer uma solicitação ativa para obter dados, enquanto um Webhook envia notificações automáticas quando um evento ocorre, sem a necessidade de uma requisição prévia. Em resumo, API é como pedir em um restaurante, e Webhook é como receber uma entrega de pizza.

### Conteúdo extraído

API e Webhook são frequentemente comparados, pois ambos são usados para comunicação entre sistemas , mas funcionam de maneiras diferentes.
✅ API é utilizada para fazer uma requisição a outro sistema de forma ativa , enviando uma solicitação para um endpoint (URL) e recebendo uma resposta no momento da requisição.
✅ Webhook é utilizado para notificar outro sistema automaticamente (via um endpoint/URL ) quando um evento acontece , sem necessidade de uma requisição prévia.
API (Application Programming Interface)
🔑 É um conjunto de regras e definições que permite que um sistema se comunique com outro em um momento específico.
Funciona por meio de requisições e respostas (geralmente via HTTP).
O cliente (aplicação que deseja informações) precisa chamar a API para obter dados ou executar uma ação.
📌 Analogia
API é como um restaurante. Você (cliente) pede um prato (requisição) ao garçom e ele traz a comida (resposta).
Exemplos práticos de API
Um sistema externo chamar a nossa API para enviar uma mensagem de texto.
Um sistema externo consultar nossa API Status da Conexão para verificar o status dentro de nosso sistema.
Um sistema externo consultar nossa API de mensagens de um protocolo para fazer um resumo do atendimento.
Webhook
🔑 É um mecanismo de notificações automáticas enviadas de um sistema para outro quando um evento acontece.
Funciona via requisições HTTP POST para um endpoint previamente configurado.
Em vez de o cliente ficar chamando uma API para verificar se há novidades ( polling ), o webhook envia a informação assim que ela estiver disponível.
📌 Analogia
Webhook é como uma entrega de pizza. Você faz o pedido e apenas aguarda. Quando a pizza estiver pronta, o entregador vai até sua casa sem você precisar ficar ligando ( polling ) para perguntar.
Exemplos práticos de Webhook
Toda vez que um mensagem é enviada ou recebida, nosso Webhook dispara um aviso para uma URL externa definida no Menu Conexões.
O Asaas notificar nosso endpoint/url do webhook-trigger quando receber um pagamento, iniciando assim um fluxo do flowbuilder.
Uma plataforma de cursos notificar nosso endpoint/url do webhook-trigger quando o usuário completar uma aula ou módulo.
Principais Diferenças
Característica API Webhook
Definição É usada para buscar ou enviar dados de forma ativa para outro sistema. É usada para receber dados automaticamente quando um evento ocorre.
Quem inicia? O cliente precisa chamar O servidor envia automaticamente
Como? O sistema A faz uma requisição para o sistema B e aguarda a resposta . O sistema B notifica automaticamente o sistema A quando algo acontece.
Quando? Quando o sistema A solicita (ativa). Assim que um evento ocorre (passiva).
Exemplo Buscar preço do Bitcoin em uma API Receber uma notificação quando o preço do Bitcoin mudar
Analogia Você liga para uma pizzaria e pede uma pizza. A pizzaria te liga quando a pizza sai para entrega.
