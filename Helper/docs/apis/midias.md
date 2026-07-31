# APIs — Mídias

Documentos nesta seção: **21**

## Índice

- **Mídias** — Método: `—` — Endpoint/URL: `—`
- **API Enviar Imagem por URL** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendURLImage`
- **API Enviar Imagem por URL** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- **API Oficial Enviar Imagem por URL** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/official/sendMediaByURL`
- **API Enviar Áudio por URL** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendURLAudio`
- **API Enviar Áudio por URL** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- **API Oficial Enviar Áudio por URL** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/official/sendMediaByURL`
- **API Enviar Áudio Base64** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendBase64AudioWhatsmeowPRO`
- **API Enviar Vídeo por URL** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendURLVideo`
- **API Enviar Vídeo por URL** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- **API Oficial Enviar Vídeo por URL** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/official/sendMediaByURL`
- **API Enviar Documento por URL** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendURLDocument`
- **API Enviar Documento por URL** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- **API Oficial Enviar Documento por URL** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/official/sendMediaByURL`
- **API Enviar Arquivos** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/send`
- **API Web Enviar Arquivos** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/webchat/messages/send`
- **API Enviar Imagem por URL para Grupos** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- **API Enviar Áudio por URL para Grupos** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- **API Enviar Vídeo por URL para Grupos** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- **API Enviar Documento por URL para Grupos** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- **API Enviar Arquivos por URL para Grupos** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`

## Mídias

- URL: `https://help.resolv.chat/principal/apis/midias/`
- Breadcrumb: `Principal > APIs > Mídias`
- ID: `17175`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Resumo / excerpt

I’m happy to help! Could you please provide the content you’d like me to work with?

### Conteúdo integral extraído

_Sem conteúdo textual extraído._

## API Enviar Imagem por URL

- URL: `https://help.resolv.chat/principal/apis/midias/api-enviar-imagem-por-url/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Imagem por URL`
- ID: `17232`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendURLImage`
- Paths detectados:
  - `/api/messages/sendURLImage`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `mimeType`, `number`

### Resumo / excerpt

BaileysEnvia uma imagem a partir de uma URL com legenda opcional. Use o endpoint POST em HTTPS com cURL ou bibliotecas de integração. Requisição inclui o número, URL da imagem, tipo MIME e legenda. Autorização é feita com um token.

### Conteúdo integral extraído

🧩 Envia uma imagem a partir de uma URL.
API: Básica
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendURLImage
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883",
"mimeType": "image/jpeg",
"caption": "teste de caption"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “body”: URL do arquivo.
➡️ “mimeType”: image/jpeg
➡️ “caption”: legenda.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendURLImage',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883",
"mimeType": "image/jpeg",
"caption": "teste de caption"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Imagem por URL

- URL: `https://help.resolv.chat/principal/apis/midias/api-enviar-imagem-por-url-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Imagem por URL`
- ID: `25355`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `fileName`, `number`, `openTicket`, `queueId`, `type`

### Resumo / excerpt

🧩 Envia uma imagem a partir de uma URL. API: Pro Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “{{celular}}”, “type”: “image”, “caption”: “Aqui vai minha legenda”, “fileName”: “algumnome.jpeg”, “openTicket”: “1”, “queueId”: “44”, “body”: “https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883″ } ➡️ “number”: telefone do destinatário no formato ddi ddd numero […]

### Conteúdo integral extraído

🧩 Envia uma imagem a partir de uma URL.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "{{celular}}",
"type": "image",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.jpeg",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: image
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"type": "image",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.jpeg",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Oficial Enviar Imagem por URL

- URL: `https://help.resolv.chat/principal/apis/midias/api-oficial-enviar-imagem-por-url/`
- Breadcrumb: `Principal > APIs > Mídias > API Oficial Enviar Imagem por URL`
- ID: `27852`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/official/sendMediaByURL`
- Paths detectados:
  - `/api/messages/official/sendMediaByURL`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `fileName`, `number`, `type`

### Resumo / excerpt

🧩 Envia uma imagem a partir de uma URL, estando com a Janela de Atendimento ao Cliente aberta. API: Oficial Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/official/sendMediaByURL Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “{{celular}}”, “type”: “image”, “caption”: “Aqui vai minha legenda”, “fileName”: “algumnome.jpeg”, “body”: “https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883″ } ➡️ “number”: telefone do destinatário […]

### Conteúdo integral extraído

🧩 Envia uma imagem a partir de uma URL, estando com a Janela de Atendimento ao Cliente aberta .
API: Oficial
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/official/sendMediaByURL
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "{{celular}}",
"type": "image",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.jpeg",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: image
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/official/sendMediaByURL',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"type": "image",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.jpeg",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Áudio por URL

- URL: `https://help.resolv.chat/principal/apis/midias/api-enviar-audio-por-url/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Áudio por URL`
- ID: `17230`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendURLAudio`
- Paths detectados:
  - `/api/messages/sendURLAudio`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `mimeType`, `number`, `ptt`

### Resumo / excerpt

The API BaileysEnvia allows sending an audio from a URL. To utilize the API, make a POST request to the endpoint ‘https://[apidoc_backendurl]/api/messages/sendURLAudio’ with required parameters such as the phone number, audio URL, MIME type, and authorization token. Use tools like cURL with HTTPS requests for integration.

### Conteúdo integral extraído

🧩 Envia um áudio a partir de uma URL.
API: Básica
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendURLAudio
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584",
"mimeType": "audio/mpeg",
"ptt": true
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “body”: URL do arquivo.
➡️ “mimeType”: audio/mpeg
➡️ “ppt”: true
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendURLAudio',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584",
"mimeType": "audio/mpeg",
"ptt": true
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Áudio por URL

- URL: `https://help.resolv.chat/principal/apis/midias/api-enviar-audio-por-url-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Áudio por URL`
- ID: `25359`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `number`, `openTicket`, `queueId`, `type`

### Resumo / excerpt

🧩 Envia um áudio a partir de uma URL. API: Pro Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “{{celular}}”, “type”: “audio”, “openTicket”: “1”, “queueId”: “44”, “body”: “https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584″ } ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números). ➡️ “type”: audio ➡️ “openTicket”:0 Não abre ticket1 Ticket – Atenção: para […]

### Conteúdo integral extraído

🧩 Envia um áudio a partir de uma URL.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "{{celular}}",
"type": "audio",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: audio
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"type": "audio",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Oficial Enviar Áudio por URL

- URL: `https://help.resolv.chat/principal/apis/midias/api-oficial-enviar-audio-por-url/`
- Breadcrumb: `Principal > APIs > Mídias > API Oficial Enviar Áudio por URL`
- ID: `27862`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/official/sendMediaByURL`
- Paths detectados:
  - `/api/messages/official/sendMediaByURL`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `number`, `type`

### Resumo / excerpt

🧩 Envia um áudio a partir de uma URL, estando com a Janela de Atendimento ao Cliente aberta. API: Oficial Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/official/sendMediaByURL Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “{{celular}}”, “type”: “audio”, “body”: “https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584″ } ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números). ➡️ […]

### Conteúdo integral extraído

🧩 Envia um áudio a partir de uma URL, estando com a Janela de Atendimento ao Cliente aberta.
API: Oficial
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/official/sendMediaByURL
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "{{celular}}",
"type": "audio",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: audio
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/official/sendMediaByURL',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"type": "audio",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Áudio Base64

- URL: `https://help.resolv.chat/principal/apis/midias/api-enviar-audio-base64-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Áudio Base64`
- ID: `23292`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendBase64AudioWhatsmeowPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendBase64AudioWhatsmeowPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `number`, `openTicket`, `ptt`, `queueId`

### Resumo / excerpt

🧩 Envia um áudio a partir do formato base64. API: Pro Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/whatsmeow/sendBase64AudioWhatsmeowPRO Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “”, “openTicket”: “1”, “queueId”: “44”, “body”: “data:audio/ogg;base64,iVBORw0a”, “ptt”: true, “caption”: “Aqui você pode colocar a TRANSCRIÇÃO DO ÁUDIO – Uma vez que o cliente não recebe áudio […]

### Conteúdo integral extraído

🧩 Envia um áudio a partir do formato base64.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendBase64AudioWhatsmeowPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"openTicket": "1",
"queueId": "44",
"body": "data:audio/ogg;base64,iVBORw0a",
"ptt": true,
"caption": "Aqui você pode colocar a TRANSCRIÇÃO DO ÁUDIO - Uma vez que o cliente não recebe áudio com caption, utilize para registrar o conteúdo enviado na plataforma"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: string base64
➡️ “ppt”: true
➡️ “caption”: legenda.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendBase64AudioWhatsmeowPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"openTicket": "1",
"queueId": "44",
"body": "data:audio/ogg;base64,iVBORw0a",
"ptt": true,
"caption": "Aqui você pode colocar a TRANSCRIÇÃO DO ÁUDIO - Uma vez que o cliente não recebe áudio com caption, utilize para registrar o conteúdo enviado na plataforma"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Vídeo por URL

- URL: `https://help.resolv.chat/principal/apis/midias/api-enviar-video-por-url/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Vídeo por URL`
- ID: `17228`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendURLVideo`
- Paths detectados:
  - `/api/messages/sendURLVideo`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `number`

### Resumo / excerpt

BaileysEnvia um áudio a partir de uma URL com a opção de legenda. Utilize o endpoint POST através do URL fornecido na API para enviar requisições HTTPS utilizando cURL ou bibliotecas de integração, incluindo o número de celular, a URL do vídeo e a legenda desejada.

### Conteúdo integral extraído

🧩 Envia um vídeo a partir de uma URL , com opção de legenda.
API: Básica
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendURLVideo
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4",
"caption": "Teste de Caption"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “body”: URL do arquivo.
➡️ “caption”: legenda.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendURLVideo',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4",
"caption": "Teste de Caption"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Vídeo por URL

- URL: `https://help.resolv.chat/principal/apis/midias/api-enviar-video-por-url-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Vídeo por URL`
- ID: `25361`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `fileName`, `number`, `openTicket`, `queueId`, `type`

### Resumo / excerpt

🧩 Envia um vídeo a partir de uma URL. API: Pro Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “{{celular}}”, “type”: “video”, “caption”: “Aqui vai minha legenda”, “fileName”: “algumnome.mp4”, “openTicket”: “1”, “queueId”: “44”, “body”: “https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4″ } ➡️ “number”: telefone do destinatário no formato ddi ddd numero […]

### Conteúdo integral extraído

🧩 Envia um vídeo a partir de uma URL.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "{{celular}}",
"type": "video",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.mp4",
"openTicket": "1",
"queueId": "44",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: video
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"type": "video",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.mp4",
"openTicket": "1",
"queueId": "44",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Oficial Enviar Vídeo por URL

- URL: `https://help.resolv.chat/principal/apis/midias/api-oficial-enviar-video-por-url/`
- Breadcrumb: `Principal > APIs > Mídias > API Oficial Enviar Vídeo por URL`
- ID: `27886`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/official/sendMediaByURL`
- Paths detectados:
  - `/api/messages/official/sendMediaByURL`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `fileName`, `number`, `type`

### Resumo / excerpt

🧩 Envia um vídeo a partir de uma URL, estando com a Janela de Atendimento ao Cliente aberta. API: Oficial Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/official/sendMediaByURL Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “{{celular}}”, “type”: “video”, “caption”: “Aqui vai minha legenda”, “fileName”: “algumnome.mp4”, “body”: “https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4″ } ➡️ “number”: telefone do destinatário […]

### Conteúdo integral extraído

🧩 Envia um vídeo a partir de uma URL, estando com a Janela de Atendimento ao Cliente aberta .
API: Oficial
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/official/sendMediaByURL
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "{{celular}}",
"type": "video",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.mp4",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: video
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/official/sendMediaByURL',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"type": "video",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.mp4",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Documento por URL

- URL: `https://help.resolv.chat/principal/apis/midias/api-enviar-documento-por-url/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Documento por URL`
- ID: `17234`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendURLDocument`
- Paths detectados:
  - `/api/messages/sendURLDocument`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `fileName`, `mimeType`, `number`

### Resumo / excerpt

The BaileysEnvia API allows users to send a document from a URL with the option to include a caption. Utilize the provided endpoint through HTTPS requests using tools like cURL or integration libraries. Include necessary parameters like phone number, document URL, filename, MIME type, and caption in the request payload along with authorization token.

### Conteúdo integral extraído

🧩 Envia um documento a partir de uma URL , com opção de legenda.
API: Básica
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendURLDocument
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"body": "https://minhaurl.com.br/meuarquivo.pdf",
"fileName": "TESTE DE NOME",
"mimeType": "application/pdf",
"caption": "Caption"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “body”: URL do arquivo.
➡️ “fileName”: nome do arquivo.
➡️ “mimeType”: application/pdf
➡️ “caption”: legenda.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendURLDocument',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"body": "https://minhaurl.com.br/meuarquivo.pdf",
"fileName": "TESTE DE NOME",
"mimeType": "application/pdf",
"caption": "Caption"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Documento por URL

- URL: `https://help.resolv.chat/principal/apis/midias/api-enviar-documento-por-url-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Documento por URL`
- ID: `21769`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `fileName`, `number`, `openTicket`, `queueId`, `type`

### Resumo / excerpt

🧩 Envia um documento a partir de uma URL. API: Pro Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “{{celular}}”, “type”: “document”, “caption”: “Aqui vai minha legenda”, “fileName”: “algumnome.pdf”, “openTicket”: “1”, “queueId”: “44”, “body”: “https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf” } ➡️ “number”: telefone do destinatário no formato ddi ddd numero […]

### Conteúdo integral extraído

🧩 Envia um documento a partir de uma URL.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "{{celular}}",
"type": "document",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.pdf",
"openTicket": "1",
"queueId": "44",
"body": "https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: document
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"type": "document",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.pdf",
"openTicket": "1",
"queueId": "44",
"body": "https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Oficial Enviar Documento por URL

- URL: `https://help.resolv.chat/principal/apis/midias/api-oficial-enviar-documento-por-url/`
- Breadcrumb: `Principal > APIs > Mídias > API Oficial Enviar Documento por URL`
- ID: `27888`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/official/sendMediaByURL`
- Paths detectados:
  - `/api/messages/official/sendMediaByURL`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `fileName`, `number`, `type`

### Resumo / excerpt

🧩 Envia um documento a partir de uma URL, estando com a Janela de Atendimento ao Cliente aberta. API: Oficial Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/official/sendMediaByURL Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “{{celular}}”, “type”: “document”, “caption”: “Aqui vai minha legenda”, “fileName”: “algumnome.pdf”, “body”: “https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf” } ➡️ “number”: telefone do destinatário […]

### Conteúdo integral extraído

🧩 Envia um documento a partir de uma URL, estando com a Janela de Atendimento ao Cliente aberta .
API: Oficial
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/official/sendMediaByURL
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "{{celular}}",
"type": "document",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.pdf",
"body": "https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: document
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/official/sendMediaByURL',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"type": "document",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.pdf",
"body": "https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Arquivos

- URL: `https://help.resolv.chat/principal/apis/midias/api-enviar-arquivos/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Arquivos`
- ID: `17226`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/send`
- Paths detectados:
  - `/api/messages/send`
- Auth Bearer citada: `True`
- Campos JSON detectados: `openTicket`

### Resumo / excerpt

Baileys API and APIdoZap API allow sending files from a URL, with the option to open a ticket and direct it to a queue. The PHP code provided can be used with tools like cURL for HTTPS requests. The endpoints for sending messages are specified along with the necessary headers and parameters for integration.

### Conteúdo integral extraído

🧩 Envia um arquivo a partir de um upload de uma programação , com opção de abrir ticket e direcionar à fila.
API: Básica, Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/send
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
array(
'medias'=> new CURLFILE('IMAGEM.JPEG'),
'number' => '5511956622626',
'openTicket' => '0',
'queueId' => '0',
'body' => 'Teste'
)
➡️ “medias”: arquivo.
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: legenda.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/send',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS => array(
'medias'=> new CURLFILE('IMAGEM.JPEG'),
'number' => '5511956622626',
'openTicket' => '0', //0 Não abre ticket e 1 Abre Ticket
'queueId' => '0', // Informe o ID da fila desejada (Se abrir ticket)
'body' => 'Teste' // Se enviado aparecerá como caption (Se abrir ticket)
),
CURLOPT_HTTPHEADER => array(
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Web Enviar Arquivos

- URL: `https://help.resolv.chat/principal/apis/midias/api-web-enviar-arquivos/`
- Breadcrumb: `Principal > APIs > Mídias > API Web Enviar Arquivos`
- ID: `29570`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/webchat/messages/send`
- Paths detectados:
  - `/api/webchat/messages/send`
- Auth Bearer citada: `True`

### Resumo / excerpt

🧩 Enviar uma mensagem com arquivo(s) de mídia (imagem, vídeo, áudio ou documento) para um visitante ativo no widget WebChat. Aceita um ou mais arquivos por requisição via multipart/form-data. API: WebChat Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/webchat/messages/send Método POST Autenticação Bearer {seutokenaqui} Payload array( ‘sessionId’ => ‘session_1745772400000_abc123’, ‘body’ => ‘Segue o documento solicitado’, […]

### Conteúdo integral extraído

🧩 Enviar uma mensagem com arquivo(s) de mídia (imagem, vídeo, áudio ou documento) para um visitante ativo no widget WebChat. Aceita um ou mais arquivos por requisição via multipart/form-data .
API: WebChat
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/webchat/messages/send
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
array(
'sessionId' => 'session_1745772400000_abc123',
'body' => 'Segue o documento solicitado',
'medias[0]' => new CURLFile('/caminho/arquivo.pdf'),
'medias[1]' => new CURLFile('/caminho/imagem.png')
)
➡️ “sessionId”: Identificador único da sessão do visitante no widget. É gerado pelo widget e pode ser obtido via webhook, pela mensagem-marcador do ticket ou pela página /visitors-live.
➡️ “body”: Texto opcional. Quando informado, vira a legenda do primeiro arquivo . Os demais arquivos usam “Arquivo: <nome-original>” como legenda padrão.
➡️ “medias”: Arquivo(s) a serem enviados. Pode ser repetido para enviar vários arquivos na mesma requisição. Tamanho máximo de 20 MB por arquivo. O tipo (imagem, vídeo, áudio ou documento) é detectado automaticamente pelo mimetype.
⚠️ Extensões permitidas: .jpg .png .gif .webp .mp4 .webm .mp3 .ogg .pdf .doc .docx .xls .xlsx .csv . MIME types aceitos: image/*, video/*, audio/*, application/pdf, application/msword, entre outros.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/webchat/messages/send',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS => array(
'sessionId' => 'session_1745772400000_abc123',
'body' => 'Segue o documento solicitado',
'medias[0]' => new CURLFile('/caminho/arquivo.pdf'),
'medias[1]' => new CURLFile('/caminho/imagem.png')
),
CURLOPT_HTTPHEADER => array(
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Imagem por URL para Grupos

- URL: `https://help.resolv.chat/principal/apis/midias/api-enviar-imagem-por-url-para-grupos-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Imagem por URL para Grupos`
- ID: `25411`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `fileName`, `number`, `openTicket`, `queueId`, `type`

### Resumo / excerpt

🧩 Envia uma imagem a partir de uma URL para um grupo específico. API: Pro Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “120363176602447147@g.us”, “type”: “image”, “caption”: “Aqui vai minha legenda”, “fileName”: “algumnome.jpeg”, “openTicket”: “1”, “queueId”: “44”, “body”: “https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883″ } ➡️ “number”: ID do grupo, fica […]

### Conteúdo integral extraído

🧩 Envia uma imagem a partir de uma URL para um grupo específico.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "120363176602447147@g.us",
"type": "image",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.jpeg",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
➡️ “type”: image
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "120363176602447147@g.us",
"type": "image",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.jpeg",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Áudio por URL para Grupos

- URL: `https://help.resolv.chat/principal/apis/midias/api-enviar-audio-por-url-para-grupos-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Áudio por URL para Grupos`
- ID: `25413`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `number`, `openTicket`, `queueId`, `type`

### Resumo / excerpt

🧩 Envia um áudio a partir de uma URL para um grupo específico. API: Pro Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “120363176602447147@g.us”, “type”: “audio”, “openTicket”: “1”, “queueId”: “44”, “body”: “https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584″ } ➡️ “number”: ID do grupo, fica no mesmo local do telefone em um […]

### Conteúdo integral extraído

🧩 Envia um áudio a partir de uma URL para um grupo específico.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "120363176602447147@g.us",
"type": "audio",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
➡️ “type”: audio
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "120363176602447147@g.us",
"type": "audio",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Vídeo por URL para Grupos

- URL: `https://help.resolv.chat/principal/apis/midias/api-enviar-video-por-url-para-grupos-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Vídeo por URL para Grupos`
- ID: `25415`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `fileName`, `number`, `openTicket`, `queueId`, `type`

### Resumo / excerpt

🧩 Envia um vídeo a partir de uma URL para um grupo específico. API: Pro Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “120363176602447147@g.us”, “type”: “video”, “caption”: “Aqui vai minha legenda”, “fileName”: “algumnome.mp4”, “openTicket”: “1”, “queueId”: “44”, “body”: “https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4″ } ➡️ “number”: ID do grupo, fica […]

### Conteúdo integral extraído

🧩 Envia um vídeo a partir de uma URL para um grupo específico.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "120363176602447147@g.us",
"type": "video",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.mp4",
"openTicket": "1",
"queueId": "44",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
➡️ “type”: video
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "120363176602447147@g.us",
"type": "video",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.mp4",
"openTicket": "1",
"queueId": "44",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Documento por URL para Grupos

- URL: `https://help.resolv.chat/principal/apis/midias/api-enviar-documento-por-url-para-grupos-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Documento por URL para Grupos`
- ID: `25417`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `fileName`, `number`, `openTicket`, `queueId`, `type`

### Resumo / excerpt

🧩 Envia um documento a partir de uma URL para um grupo específico. API: Pro Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “120363176602447147@g.us”, “type”: “document”, “caption”: “Aqui vai minha legenda”, “fileName”: “algumnome.pdf”, “openTicket”: “1”, “queueId”: “44”, “body”: “https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf” } ➡️ “number”: ID do grupo, fica […]

### Conteúdo integral extraído

🧩 Envia um documento a partir de uma URL para um grupo específico.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "120363176602447147@g.us",
"type": "document",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.pdf",
"openTicket": "1",
"queueId": "44",
"body": "https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
➡️ “type”: document
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "120363176602447147@g.us",
"type": "document",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.pdf",
"openTicket": "1",
"queueId": "44",
"body": "https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Arquivos por URL para Grupos

- URL: `https://help.resolv.chat/principal/apis/midias/api-enviar-arquivos-por-url-para-grupos-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Arquivos por URL para Grupos`
- ID: `21771`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `fileName`, `number`, `openTicket`, `queueId`, `type`

### Resumo / excerpt

🧩 Envia um arquivo a partir de uma URL para um grupo específico. API: Pro Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “120363176602447147@g.us”, “type”: “image”, //audio, video, document “caption”: “Minha legenda em grupo”, “fileName”: “algumacoisa.jpeg”, “openTicket”: “1”, “queueId”: “44”, “body”: “https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883″ } ➡️ “number”: ID […]

### Conteúdo integral extraído

🧩 Envia um arquivo a partir de uma URL para um grupo específico.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "120363176602447147@g.us",
"type": "image", //audio, video, document
"caption": "Minha legenda em grupo",
"fileName": "algumacoisa.jpeg",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
➡️ “type”: image
, audio
, video
ou document
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "120363176602447147@g.us",
"type": "image", //audio, video, document
"caption": "Minha legenda em grupo",
"fileName": "algumacoisa.jpeg",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
