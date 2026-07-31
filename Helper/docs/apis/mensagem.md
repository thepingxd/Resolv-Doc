# APIs — Mensagem

Documentos nesta seção: **27**

## Índice

- **Mensagem** — Método: `—` — Endpoint/URL: `—`
- **API Digitando…** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/isTyping`
- **API Digitando….** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendComposingPRO`
- **API Gravando…** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/isRecording`
- **API Gravando….** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendComposingPRO`
- **API Mensagem de Texto** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/send`
- **API Mensagem de Texto via LID** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendTextPROLid`
- **API Web Mensagem de Texto** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/webchat/messages/send`
- **API Oficial Mensagem** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendOfficialData`
- **API Oficial Mensagem Template** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendMetaCustom`
- **API Oficial Mensagem Template sem variável** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendMetaCustom`
- **API Oficial Template sem variável (Hub)** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendOfficial`
- **API Oficial Template com variável (Hub)** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendOfficial`
- **API Oficial Template Customizado (Hub)** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendOfficialCustom`
- **API Mensagem Interna** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/internal/send`
- **API Mensagem para Grupos** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendGroup`
- **API Mensagem para Grupos** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendTextGroupPRO`
- **API Mensagem de Lista** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendList`
- **API Mensagem de Lista** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendListPRO`
- **API Oficial Mensagem de Lista** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendInteractive`
- **API Mensagem via Flowbuilder** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/flowbuilderStart`
- **API Mensagem via Typebot** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/typebotStart`
- **API Criar Agendamento** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/schedules`
- **API Deletar Agendamento** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/schedules/delete`
- **API Enviar Contato** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendContact`
- **API Obter Mensagens por Protocolo** — Método: `GET` — Endpoint/URL: `https://api.resolv.chat/api/tickets/messages/6126, https://api.resolv.chat/api/tickets/messages/{protocol}`
- **API Obter Mensagens Template Meta** — Método: `GET` — Endpoint/URL: `https://api.resolv.chat/api/whatsapptemplates`

## Mensagem

- URL: `https://help.resolv.chat/principal/apis/mensagem/`
- Breadcrumb: `Principal > APIs > Mensagem`
- ID: `17173`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Resumo / excerpt

I’m here to help! Just provide me with the content you’d like a concise excerpt of, and I’ll summarize it for you.

### Conteúdo integral extraído

_Sem conteúdo textual extraído._

## API Digitando…

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-digitando/`
- Breadcrumb: `Principal > APIs > Mensagem > API Digitando…`
- ID: `17751`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/isTyping`
- Paths detectados:
  - `/api/messages/isTyping`
- Auth Bearer citada: `True`
- Campos JSON detectados: `number`, `tempo`

### Resumo / excerpt

The API BaileysAltera allows you to change the status to “Typing…” for a defined period. It requires a POST method with authentication using a Bearer token. Include the recipient’s phone number and duration in the payload. Utilize the provided code samples for HTTPS requests using cURL or integration libraries.

### Conteúdo integral extraído

🧩 Altera o status para Digitando… por um tempo definido.
API: Básica
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/isTyping
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"tempo": 5000
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “tempo”: somente número (1000 corresponde a 1 segundo).
Modelos
PHP
Flowbuilder
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/isTyping',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"tempo": 5000,
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
FLOWBUILDER
Insira o código em um bloco de “Http Request / Code” do tipo REQUISIÇÃO .
Os trechos delimitados por {{...}}
são placeholders no formato Mustaches e não precisam ser alterados . Eles serão automaticamente substituídos pelos valores correspondentes no momento da execução.
// definir
let endpoint = "https://{{backendURL}}/api/messages/isTyping";
let method = "POST";
let payload = {
"number": "{{number}}",
"tempo": 5000
};
let authorization = "{{connection_token}}";
// estrutura
try {
const response = await axios({
url: endpoint,
method: method,
headers: {
'Content-Type': 'application/json',
'Authorization': 'Bearer ' + authorization
},
data: payload,
maxBodyLength: Infinity
});
return response.data;
} catch (error) {
return "Algo deu errado: " + error.message;
}

## API Digitando….

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-digitando-pro/`
- Breadcrumb: `Principal > APIs > Mensagem > API Digitando….`
- ID: `21339`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendComposingPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendComposingPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `number`

### Resumo / excerpt

The APIdoZapPro API alters the status to “Typing…” until changed to “pause” or a message is sent. Pre-requisites for API usage can be found. Endpoint: https://[apidoc_backendurl]/api/messages/whatsmeow/sendComposingPROPI. Method: POST. Authentication: Bearer {yourtoken}. Payload includes recipient number, status (composing/paused), and caption (audio).

### Conteúdo integral extraído

🧩 Altera o status para Digitando… até que mude para “pause” ou que envie uma mensagem.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendComposingPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"body": "composing", //composing, paused
"caption": "" // audio
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “body”: composing
para ficar digitando…, e paused
para parar.
➡️ “caption”: “” para ficar digitando…, e audio
para gravando…
Modelos
PHP
Flowbuilder
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendComposingPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"body": "composing",
"caption": ""
}',
// "body": "composing" ou "paused"
// "caption": "audio" para gravando
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
FLOWBUILDER
Insira o código em um bloco de “Http Request / Code” do tipo REQUISIÇÃO .
Os trechos delimitados por {{...}}
são placeholders no formato Mustaches e não precisam ser alterados . Eles serão automaticamente substituídos pelos valores correspondentes no momento da execução.
// definir
let endpoint = "https://{{backendURL}}/api/messages/whatsmeow/sendComposingPRO";
let method = "POST";
let payload = {
"number": "{{number}}",
"body": "composing",
"caption": ""
};
let authorization = "{{connection_token}}";
// estrutura
try {
const response = await axios({
url: endpoint,
method: method,
headers: {
'Content-Type': 'application/json',
'Authorization': 'Bearer ' + authorization
},
data: payload,
maxBodyLength: Infinity
});
return response.data;
} catch (error) {
return "Algo deu errado: " + error.message;
}

## API Gravando…

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-gravando/`
- Breadcrumb: `Principal > APIs > Mensagem > API Gravando…`
- ID: `17753`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/isRecording`
- Paths detectados:
  - `/api/messages/isRecording`
- Auth Bearer citada: `True`
- Campos JSON detectados: `number`, `tempo`

### Resumo / excerpt

A API BaileysAltera permite mudar o status para “Gravando…” por um período definido. É necessário fornecer o número do destinatário e o tempo desejado em milissegundos. As instruções detalham o endpoint, método, autenticação e estrutura do payload para uso em ferramentas como cURL, Flowbuilder e N8N.

### Conteúdo integral extraído

🧩 Altera o status para Gravando… por um tempo definido.
API: Básica
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/isRecording
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"tempo": 5000
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “tempo”: somente número (1000 corresponde a 1 segundo).
Modelos
PHP
Flowbuilder
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/isRecording',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"tempo": 5000,
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
FLOWBUILDER
Insira o código em um bloco de “Http Request / Code” do tipo REQUISIÇÃO .
Os trechos delimitados por {{...}}
são placeholders no formato Mustaches e não precisam ser alterados . Eles serão automaticamente substituídos pelos valores correspondentes no momento da execução.
// definir
let endpoint = "https://{{backendURL}}/api/messages/isRecording";
let method = "POST";
let payload = {
"number": "{{number}}",
"tempo": 5000
};
let authorization = "{{connection_token}}";
// estrutura
try {
const response = await axios({
url: endpoint,
method: method,
headers: {
'Content-Type': 'application/json',
'Authorization': 'Bearer ' + authorization
},
data: payload,
maxBodyLength: Infinity
});
return response.data;
} catch (error) {
return "Algo deu errado: " + error.message;
}

## API Gravando….

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-gravando-pro/`
- Breadcrumb: `Principal > APIs > Mensagem > API Gravando….`
- ID: `21341`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendComposingPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendComposingPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `number`

### Resumo / excerpt

The APIdoZapPro API alters the status to “Recording…” until changed to “pause” or a message is sent. Use the provided endpoint for POST method authentication with a Bearer token, specifying the recipient’s number, message status (“composing” or “paused”), and caption. Utilize the code in HTTPS requests with tools like cURL.

### Conteúdo integral extraído

🧩 Altera o status para Gravando… até que mude para “pause” ou que envie uma mensagem.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendComposingPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"body": "composing", //composing, paused
"caption": "audio"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “body”: composing
para ficar digitando…, e paused
para parar.
➡️ “caption”: audio
para ficar gravando…, e “” para digitando…
Modelos
PHP
Flowbuilder
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendComposingPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"body": "composing",
"caption": "audio"
}',
// "body": "composing" ou "paused"
// "caption": "audio" para gravando
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
FLOWBUILDER
Insira o código em um bloco de “Http Request / Code” do tipo REQUISIÇÃO .
Os trechos delimitados por {{...}}
são placeholders no formato Mustaches e não precisam ser alterados . Eles serão automaticamente substituídos pelos valores correspondentes no momento da execução.
// definir
let endpoint = "https://{{backendURL}}/api/messages/whatsmeow/sendComposingPRO";
let method = "POST";
let payload = {
"number": "{{number}}",
"body": "composing",
"caption": "audio"
};
let authorization = "{{connection_token}}";
// estrutura
try {
const response = await axios({
url: endpoint,
method: method,
headers: {
'Content-Type': 'application/json',
'Authorization': 'Bearer ' + authorization
},
data: payload,
maxBodyLength: Infinity
});
return response.data;
} catch (error) {
return "Algo deu errado: " + error.message;
}

## API Mensagem de Texto

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-de-texto/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem de Texto`
- ID: `16125`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/send`
- Paths detectados:
  - `/api/messages/send`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `number`, `openTicket`, `queueId`

### Resumo / excerpt

BaileysEnvia uma mensagem de texto com a opção de abrir um ticket e atribuir a conversa a uma fila. O endpoint para essa ação é https://[apidoc_backendurl]/api/messages/send, utilizando o método POST e autenticação Bearer {seutokenaqui}. O payload inclui o número do destinatário, a abertura do ticket, o ID da fila e a mensagem.

### Conteúdo integral extraído

🧩 Envia uma mensagem de texto , com opções de abrir um ticket e atribuir a conversa à uma fila.
API: Básica, Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/send
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"openTicket": "1",
"queueId": "16",
"body": "Bem vindo Lead"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção : para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: Mensagem.
Modelos
PHP
Flowbuilder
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
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"openTicket": "0",
"queueId": "0",
"body": "Olá, tudo bem?"
}',
// "openTicket": "0", 0 Não abre ticket e 1 Abre Ticket
// "queueId": "0", ID da fila desejada (necessário definir se abrir ticket)
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
FLOWBUILDER
Insira o código em um bloco de “Http Request / Code” do tipo REQUISIÇÃO .
Os trechos delimitados por {{...}}
são placeholders no formato Mustaches e não precisam ser alterados . Eles serão automaticamente substituídos pelos valores correspondentes no momento da execução.
// definir
let endpoint = "https://{{backendURL}}/api/messages/send";
let method = "POST";
let payload = {
"number": "{{number}}",
"openTicket": "0",
"queueId": "0",
"body": "Mensagem enviada pelo FlowBuilder"
};
let authorization = "{{connection_token}}";
// estrutura
try {
const response = await axios({
url: endpoint,
method: method,
headers: {
'Content-Type': 'application/json',
'Authorization': 'Bearer ' + authorization
},
data: payload,
maxBodyLength: Infinity
});
return response.data;
} catch (error) {
return "Algo deu errado: " + error.message;
}

## API Mensagem de Texto via LID

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-de-texto-via-lid/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem de Texto via LID`
- ID: `30135`
- Modificado: `2026-07-06T15:35:04`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendTextPROLid`
- Paths detectados:
  - `/api/messages/whatsmeow/sendTextPROLid`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `number`, `openTicket`, `queueId`

### Resumo / excerpt

Envia uma mensagem de texto via LID (em vez de número do telefone), com opções de abrir um ticket e atribuir a conversa à uma fila. API: Pro Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/whatsmeow/sendTextPROLid Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “903280432480329@lid”, “openTicket”: “1”, “queueId”: “16”, “body”: “Bem vindo Lead” […]

### Conteúdo integral extraído

Envia uma mensagem de texto via LID (em vez de número do telefone) , com opções de abrir um ticket e atribuir a conversa à uma fila.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendTextPROLid
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "903280432480329@lid",
"openTicket": "1",
"queueId": "16",
"body": "Bem vindo Lead"
}
➡️ “number”: LID do destinatário.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção : para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: Mensagem.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendTextPROLid',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "903280432480329@lid",
"openTicket": "0",
"queueId": "0",
"body": "Olá, tudo bem?"
}',
// "openTicket": "0", 0 Não abre ticket e 1 Abre Ticket
// "queueId": "0", ID da fila desejada (necessário definir se abrir ticket)
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Web Mensagem de Texto

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-web-mensagem-de-texto/`
- Breadcrumb: `Principal > APIs > Mensagem > API Web Mensagem de Texto`
- ID: `29559`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/webchat/messages/send`
- Paths detectados:
  - `/api/webchat/messages/send`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `sessionId`

### Resumo / excerpt

🧩 Enviar uma mensagem de texto para um visitante ativo no widget WebChat, identificado pelo sessionId. API: WebChat Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/webchat/messages/send Método POST Autenticação Bearer {seutokenaqui} Payload { “sessionId”: “session_1745772400000_abc123”, “body”: “Olá! Em que posso te ajudar?” } ➡️ “sessionId”: Identificador único da sessão do visitante no widget. É gerado […]

### Conteúdo integral extraído

🧩 Enviar uma mensagem de texto para um visitante ativo no widget WebChat, identificado pelo sessionId .
API: WebChat
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/webchat/messages/send
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"sessionId": "session_1745772400000_abc123",
"body": "Olá! Em que posso te ajudar?"
}
➡️ “sessionId”: Identificador único da sessão do visitante no widget. É gerado pelo widget e pode ser obtido via webhook, pela mensagem-marcador do ticket ou pela página /visitors-live.
➡️ “body”: Conteúdo da mensagem que será entregue ao visitante em tempo real.
⚠️ Ticket aberto ou pendente . Tickets fechados não recebem mensagens.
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
CURLOPT_POSTFIELDS =>'{
"sessionId": "session_1745772400000_abc123",
"body": "Olá! Em que posso te ajudar?"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Oficial Mensagem

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-oficial-mensagem/`
- Breadcrumb: `Principal > APIs > Mensagem > API Oficial Mensagem`
- ID: `17181`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendOfficialData`
- Paths detectados:
  - `/api/messages/sendOfficialData`
- Auth Bearer citada: `True`
- Campos JSON detectados: `number`, `text`

### Resumo / excerpt

The OfficialEnvia API allows sending text messages within a 24-hour window. Utilize the provided endpoint for POST requests and follow the outlined prerequisites. Use the code snippet for HTTPS requests using tools like cURL, ensuring the necessary headers and payload are included for successful message delivery.

### Conteúdo integral extraído

🧩 Envia uma mensagem de texto pela API oficial, estando com a Janela de Atendimento ao Cliente aberta .
API: Oficial
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendOfficialData
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"text": "Texto API OFICIAL"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “text”: texto da mensagem
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendOfficialData',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"text": "Texto API OFICIAL"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Oficial Mensagem Template

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-oficial-mensagem-template/`
- Breadcrumb: `Principal > APIs > Mensagem > API Oficial Mensagem Template`
- ID: `26978`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendMetaCustom`
- Paths detectados:
  - `/api/messages/sendMetaCustom`
- Auth Bearer citada: `True`
- Campos JSON detectados: `index`, `language`, `name`, `number`, `openTicket`, `parameters`, `payload`, `queueId`, `sub_type`, `template`, `text`, `type`

### Resumo / excerpt

🧩 Envia uma mensagem template pela API oficial, estando previamente aprovada. API: Oficial Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/sendMetaCustom Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “”, “name”: “vars_001”, “language”: “pt_BR”, “openTicket”: 1, “queueId”: 100, “template”: [ { “type”: “header”, “parameters”: [ { “type”: “text”, “text”: “Texto cabeçalho” } ] }, { “type”: […]

### Conteúdo integral extraído

🧩 Envia uma mensagem template pela API oficial, estando previamente aprovada.
API: Oficial
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendMetaCustom
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"name": "vars_001",
"language": "pt_BR",
"openTicket": 1,
"queueId": 100,
"template": [
{
"type": "header",
"parameters": [
{
"type": "text",
"text": "Texto cabeçalho"
}
]
},
{
"type": "body",
"parameters": [
{
"type": "text",
"text": "Maria"
},
{
"type": "text",
"text": "Festa do Peão"
},
{
"type": "text",
"text": "15/01/2028"
}
]
},
{
"type": "button",
"sub_type": "quick_reply",
"index": "0",
"parameters": [
{
"type": "payload",
"payload": "Contato"
}
]
}
]
}
➡️ “ number “: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “ name “: nome do template idêntico ao aprovado na Meta.
➡️ “ language “: idioma idêntico ao aprovado na Meta.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
⚠️ Atenção:
– se “openTicket”= 0 (o ticket será encerrado).
– Se “openTicket”= 1 e “queueId”=0 status do ticket permanece como estava.
– Se “openTicket”= 1 e “queueId”=n status do ticket muda para “Aguardando”.
➡️ “ queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
).
➡️ “ template “:
– type : header
, body
ou button
(adicione os types conforme seu template aprovado na Meta)
⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡
TYPE header
– parameters :
— > type : dentro do header pode ser text
, image
, video
, document
ou location
💬 exemplo texto
“type”: “header”,
“parameters”: [
{
“type”: “text”,
“text”: “Meu cabeçalho”
}
]
📸 exemplo imagem
“type”: “header”,
“parameters”: [
{
“type” : “image” ,
“image” : {
“link” : “https://…”
}
]
🎵 exemplo áudio
// a Meta não tem suporte a Áudio no cabeçalho
🎥 exemplo vídeo
“type”: “header”,
“parameters”: [
{
“type” : “video” ,
“video” : {
“link” : “https://…”
}
]
📄 exemplo documento
“type”: “header”,
“parameters”: [
{
“type” : “document” ,
“document” : {
“link” : “https://…”
“filename”: “livro.pdf”
}
]
📍 exemplo localização
“type”: “header”,
“parameters”: [
{
“type” : “location” ,
“location” : {
“latitude” : -22.950762,
“longitude” : -43.2135083 ,
“name” : “Cristo Redentor” ,
“address” : “texto do endereço”
}
]
🚨 Adicione o parâmetro exato de seu template cadastrado na Meta, lembrando que ela só permite 1 header por template.
⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡
TYPE body
– parameters :
— > type : dentro do body pode ser text
💬 exemplo texto
“type”: “text”,
“text”: “O valor da sua variável aqui”
🚨 Adicione mais parâmetros de texto conforme cadastrado no seu template da META, e seguindo exatamente a ordem das variáveis.
⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡⚡
TYPE button
– sub_type : dentro do button pode ser quick_reply
, url
, copy_code
ou flow
– index : número que representa a ordem do botão. Deve começar pelo 0 (zero), próximo botão ser 1, próximo ser 2… O importante aqui é que o número deve ser exatamente a ordem que foi cadastrada no template.
– parameters :
— > type : dentro do button pode ser payload
, text
, coupon_code
ou action
exemplo para quick_reply
“type”: “payload”,
“payload”: “Texto invisível de retorno para o webhook”
exemplo para url dinâmica
“type”: “text”,
“text”: “pagina-de-vendas”
// Text é a Parte dinâmica da URL: site.com/{{1}}
exemplo para copy_code
“type”: “coupon_code”,
“coupon_code”: “texto a ser copiado aqui”
exemplo para flow
“type”: “action”,
“action”: {
“flow_token” : “id_da_sessao” ,
“flow_action_data” : {
“chave” : “valor”
}
🚨 Botões que não contem variável, como o botão URL Estático e o Botão Ligação (Call) não precisam ser colocados no payload. Coloque apenas os botões que possuem variáveis, e lembre-se de colocar o index dele na ordem correta conforme o template cadastrado na Meta.
🚨 Botões Quick Reply só podem ser usados juntos com outros quick reply. Não podem ser utilizados com URL, Copy Code ou outros.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendMetaCustom',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"name": "vars_001",
"language": "pt_BR",
"openTicket": 1,
"queueId": 100,
"template": [
{
"type": "header",
"parameters": [
{
type": "text",
"text": "Texto cabeçalho"
}
]
},
{
"type": "body",
"parameters": [
{
"type": "text",
"text": "Maria"
},
{
"type": "text",
"text": "Festa do Peão"
},
{
"type": "text",
"text": "15/01/2028"
}
]
},
{
"type": "button",
"sub_type": "quick_reply",
"index": "0",
"parameters": [
{
"type": "payload",
"payload": "Contato"
}
]
}
]
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Oficial Mensagem Template sem variável

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-oficial-mensagem-template-sem-variavel/`
- Breadcrumb: `Principal > APIs > Mensagem > API Oficial Mensagem Template sem variável`
- ID: `27921`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendMetaCustom`
- Paths detectados:
  - `/api/messages/sendMetaCustom`
- Auth Bearer citada: `True`
- Campos JSON detectados: `language`, `name`, `number`, `openTicket`, `queueId`, `template`

### Resumo / excerpt

🧩 Envia uma mensagem template pela API oficial, estando previamente aprovada. API: Oficial Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/sendMetaCustom Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “”, “name”: “vars_001”, “language”: “pt_BR”, “openTicket”: 1, “queueId”: 100, “template”: [] } ➡️ “number“: telefone do destinatário no formato ddi ddd numero (somente números). ➡️ “name“: nome do […]

### Conteúdo integral extraído

🧩 Envia uma mensagem template pela API oficial, estando previamente aprovada.
API: Oficial
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendMetaCustom
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"name": "vars_001",
"language": "pt_BR",
"openTicket": 1,
"queueId": 100,
"template": []
}
➡️ “ number “: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “ name “: nome do template.
➡️ “ language “: idioma.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “ template “: array vazio
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendMetaCustom',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"name": "vars_001",
"language": "pt_BR",
"openTicket": 1,
"queueId": 100,
"template": []
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Oficial Template sem variável (Hub)

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-oficial-template-sem-variavel-hub/`
- Breadcrumb: `Principal > APIs > Mensagem > API Oficial Template sem variável (Hub)`
- ID: `17183`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendOfficial`
- Paths detectados:
  - `/api/messages/sendOfficial`
- Auth Bearer citada: `True`
- Campos JSON detectados: `language`, `name`, `number`

### Resumo / excerpt

The OficialEnvia API allows sending approved template messages without variables. To utilize, send a POST request to the endpoint: https://[helpers valor=backendurl]/api/messages/sendOfficial. Include necessary data such as number, name, and language in the HTTPS request body along with an authorization token. Use tools like cURL for integration.

### Conteúdo integral extraído

🧩 Envia uma mensagem template SEM variável pela API oficial, estando previamente aprovada.
API: Oficial Hub
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendOfficial
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"name": "vars_001",
"language": "pt_BR"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “name”: nome do template.
➡️ “language”: idioma.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendOfficial',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"name": "vars_001",
"language": "pt_BR"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Oficial Template com variável (Hub)

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-oficial-template-com-variavel-hub/`
- Breadcrumb: `Principal > APIs > Mensagem > API Oficial Template com variável (Hub)`
- ID: `17342`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendOfficial`
- Paths detectados:
  - `/api/messages/sendOfficial`
- Auth Bearer citada: `True`
- Campos JSON detectados: `language`, `name`, `number`, `parameter_name`, `template`, `text`, `type`

### Resumo / excerpt

The API endpoint “https://[helpers valor=backendurl]/api/messages/sendOfficial” allows sending approved template messages with variables. Utilize the provided code snippet for HTTPS requests using tools like cURL or integration libraries. Include necessary headers like Content-Type and Authorization with a bearer token for authentication.

### Conteúdo integral extraído

🧩 Envia uma mensagem template COM variável pela API oficial, estando previamente aprovada.
API: Oficial Hub
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendOfficial
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"name": "vars_001",
"language": "pt_BR",
"template": [
{
"type": "text",
"parameter_name": "variavel 1",
"text": "valor 1"
},
{
"type": "text",
"parameter_name": "variavel 2",
"text": "Valor 2"
},
{
"type": "text",
"parameter_name": "variavel 3",
"text": "Valor 3"
}
]
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “name”: nome do template.
➡️ “language”: idioma.
➡️ “template”:
– type: tipo da variável
– parameter_name: nome da variável definido no template (key)
– text: valor da variável (value)
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendOfficial',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"name": "vars_001",
"language": "pt_BR",
"template": [
{
"type": "text",
"parameter_name": "variavel 1",
"text": "valor 1"
},
{
"type": "text",
"parameter_name": "variavel 2",
"text": "Valor 2"
},
{
"type": "text",
"parameter_name": "variavel 3",
"text": "Valor 3"
}
]
}',
// "parameter_name": utilize o nome da variável definido no template
// "text": defina o valor da variável
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Oficial Template Customizado (Hub)

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-oficial-template-customizado-hub/`
- Breadcrumb: `Principal > APIs > Mensagem > API Oficial Template Customizado (Hub)`
- ID: `17344`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendOfficialCustom`
- Paths detectados:
  - `/api/messages/sendOfficialCustom`
- Auth Bearer citada: `True`
- Campos JSON detectados: `image`, `index`, `language`, `link`, `name`, `number`, `parameters`, `payload`, `sub_type`, `template`, `type`

### Resumo / excerpt

The OfficialEnvia API allows sending custom template messages after approval. To utilize, make a POST request to the endpoint provided, including specific parameters such as number, name, language, and template details. Use cURL or integration libraries with HTTPS requests, ensuring proper headers and authorization token for successful API interaction.

### Conteúdo integral extraído

🧩 Envia uma mensagem template customizado pela API oficial, estando previamente aprovada.
API: Oficial Hub
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendOfficialCustom
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"name": "vars_001",
"language": "pt_BR",
"template": [
{
"type": "header",
"parameters": [{
"type": "image",
"image": {
"link": "https://URL/wp-content/uploads/2024/03/front-view-woman-holding-smartphone-removebg-preview.png"
}
]
}, {
"type": "button",
"sub_type": "quick_reply",
"index": "0",
"parameters": [{
"type": "payload",
"payload": "Descadastrar"
}
]
}, {
"type": "button",
"sub_type": "quick_reply",
"index": "1",
"parameters": [{
"type": "payload",
"payload": "Alterar Contato"
}
]
}
]
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “name”: nome do template.
➡️ “language”: idioma.
➡️ “template”:
– type: tipo da variável
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendOfficialCustom',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"name": "vars_001",
"language": "pt_BR",
"template": [
{
"type": "header",
"parameters": [{
"type": "image",
"image": {
"link": "https://URL/wp-content/uploads/2024/03/front-view-woman-holding-smartphone-removebg-preview.png"
}
]
}, {
"type": "button",
"sub_type": "quick_reply",
"index": "0",
"parameters": [{
"type": "payload",
"payload": "Descadastrar"
}
]
}, {
"type": "button",
"sub_type": "quick_reply",
"index": "1",
"parameters": [{
"type": "payload",
"payload": "Alterar Contato"
}
]
}
]
}
',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Mensagem Interna

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-interna/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem Interna`
- ID: `16206`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/internal/send`
- Paths detectados:
  - `/api/messages/internal/send`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `ticketId`

### Resumo / excerpt

A API TodasEnvia mensagens de comunicação interna (whisper) dentro do sistema. O endpoint para utilizá-la é https://[apidoc_backendurl]/api/messages/internal/send com método POST e autenticação Bearer {seutokenaqui}. O payload inclui “ticketId” e “body”. O “ticketId” é o ID do Ticket encontrado entre parênteses em uma conversa.

### Conteúdo integral extraído

🧩 Envia uma mensagem de comunicação interna (whisper) , sendo visível somente dentro do sistema.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/internal/send
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"ticketId": "33461",
"body": "Lead precisa de retorno no pedido"
}
➡️ “ticketId”: ID do Ticket.
– o ticketId é o número que fica entre parênteses em uma conversa.
Por exemplo:
João da Silva (52) | #25678
– nessa situação o ticketId é o 52
– o numero 25678 seria o protocolo (não deve ser usado nessa api)
➡️ “body”: Mensagem Interna.
Modelos
PHP
Flowbuilder
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/internal/send',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"ticketId": "33461",
"body": "Lead precisa de retorno no pedido"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
FLOWBUILDER
Insira o código em um bloco de “Http Request / Code” do tipo REQUISIÇÃO .
Os trechos delimitados por {{...}}
são placeholders no formato Mustaches e não precisam ser alterados . Eles serão automaticamente substituídos pelos valores correspondentes no momento da execução.
// definir
let endpoint = "https://{{backendURL}}/api/messages/internal/send";
let method = "POST";
let payload = {
"ticketId": "{{ticket_id}}",
"body": "Mensagem Interna pelo Flow"
};
let authorization = "{{connection_token}}";
// estrutura
try {
const response = await axios({
url: endpoint,
method: method,
headers: {
'Content-Type': 'application/json',
'Authorization': 'Bearer ' + authorization
},
data: payload,
maxBodyLength: Infinity
});
return response.data;
} catch (error) {
return "Algo deu errado: " + error.message;
}

## API Mensagem para Grupos

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-para-grupos/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem para Grupos`
- ID: `17162`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendGroup`
- Paths detectados:
  - `/api/messages/sendGroup`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `connections`, `headerParameters`, `id`, `instanceId`, `jsonBody`, `meta`, `method`, `name`, `nodes`, `number`, `openTicket`, `options`, `parameters`, `pinData`, `position`, `queueId`, `sendBody`, `sendHeaders`, `specifyBody`, `type`, `typeVersion`, `url`, `value`

### Resumo / excerpt

BaileysEnvia uma mensagem de texto para um Grupo, com opções de abrir um ticket e atribuir a conversa à uma fila. Utilize o endpoint “https://[apidoc_backendurl]/api/messages/sendGroup” com autenticação Bearer {seutokenaqui} e um payload contendo o número do grupo, a abertura do ticket, o ID da fila desejada e a mensagem.

### Conteúdo integral extraído

🧩 Envia uma mensagem de texto para um Grupo , com opções de abrir um ticket e atribuir a conversa à uma fila.
API: Básica
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendGroup
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "34324434543543212", //ID do grupo
"openTicket": "1",
"queueId": "23",
"body": "Olá pessoal"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum ,
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção : para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: Mensagem.
Modelos
API
Flowbuilder
N8N
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendGroup',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "34324434543543212",
"openTicket": "0",
"queueId": "0",
"body": "Teste"
}',
// "openTicket": "0", 0 Não abre ticket e 1 Abre Ticket
// "queueId": "0", ID da fila desejada (necessário definir se abrir ticket)
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
FLOWBUILDER
Insira o código em um bloco de “Http Request / Code” do tipo REQUISIÇÃO .
Os trechos delimitados por {{...}}
são placeholders no formato Mustaches e não precisam ser alterados . Eles serão automaticamente substituídos pelos valores correspondentes no momento da execução.
// definir
let endpoint = "https://{{backendURL}}/api/messages/sendGroup";
let method = "POST";
let payload = {
"number": "120363181268041352",
"openTicket": "1",
"queueId": "0",
"body": "Mensagem de Grupo Flow"
};
let authorization = "{{connection_token}}";
// estrutura
try {
const response = await axios({
url: endpoint,
method: method,
headers: {
'Content-Type': 'application/json',
'Authorization': 'Bearer ' + authorization
},
data: payload,
maxBodyLength: Infinity
});
return response.data;
} catch (error) {
return "Algo deu errado: " + error.message;
}
N8N
Copie o código e cole em qualquer ponto do seu fluxo no N8N para adicionar o nó.
{
"meta": {
"instanceId": "9fa9daca05c0090113cca7c701b0ce40a3a913034a045b3177740db7d5f7726e"
},
"nodes": [
{
"parameters": {
"method": "POST",
"url": "=https://{{ $item(\"0\").$node[\"Credenciais\"].json[\"backend_url\"] }}/api/messages/sendGroup",
"sendHeaders": true,
"headerParameters": {
"parameters": [
{
"name": "Authorization",
"value": "={{ $item(\"0\").$node[\"Credenciais\"].json[\"token\"] }}"
}
]
},
"sendBody": true,
"specifyBody": "json",
"jsonBody": "={\n \"number\": \"{{ $item(\"0\").$node[\"Credenciais\"].json[\"grupo\"] }}\",\n \"openTicket\": \"1\",\n \"queueId\": \"0\",\n \"body\": \"Mensagem de Grupo N8N\"\n}",
"options": {}
},
"id": "58daaaa0-e2d0-46a1-8ca0-21802e2d9659",
"name": "Mensagem para Grupos",
"type": "n8n-nodes-base.httpRequest",
"typeVersion": 4.2,
"position": [
1380,
480
]
}
],
"connections": {},
"pinData": {}
}

## API Mensagem para Grupos

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-para-grupos-pro/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem para Grupos`
- ID: `21754`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendTextGroupPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendTextGroupPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `connections`, `headerParameters`, `id`, `instanceId`, `jsonBody`, `meta`, `method`, `name`, `nodes`, `number`, `openTicket`, `options`, `parameters`, `pinData`, `position`, `queueId`, `sendBody`, `sendHeaders`, `specifyBody`, `type`, `typeVersion`, `url`, `value`

### Resumo / excerpt

🧩 Envia uma mensagem de texto para um Grupo, com opções de abrir um ticket e atribuir a conversa à uma fila. API: Pro Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/whatsmeow/sendTextGroupPRO Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “34324434543543212@g.us”, //ID do grupo “openTicket”: “1”, “queueId”: “23”, “body”: “Olá pessoal” } ➡️ “number”: […]

### Conteúdo integral extraído

🧩 Envia uma mensagem de texto para um Grupo , com opções de abrir um ticket e atribuir a conversa à uma fila.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendTextGroupPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "34324434543543212@g.us", //ID do grupo
"openTicket": "1",
"queueId": "23",
"body": "Olá pessoal"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum .
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção : para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: Mensagem.
Modelos
API
Flowbuilder
N8N
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendTextGroupPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "34324434543543212@g.us",
"openTicket": "0",
"queueId": "0",
"body": "Teste"
}',
// "openTicket": "0", 0 Não abre ticket e 1 Abre Ticket
// "queueId": "0", ID da fila desejada (necessário definir se abrir ticket)
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
FLOWBUILDER
Insira o código em um bloco de “Http Request / Code” do tipo REQUISIÇÃO .
Os trechos delimitados por {{...}}
são placeholders no formato Mustaches e não precisam ser alterados . Eles serão automaticamente substituídos pelos valores correspondentes no momento da execução.
// definir
let endpoint = "https://{{backendURL}}/api/messages/whatsmeow/sendTextGroupPRO";
let method = "POST";
let payload = {
"number": "120363181268041352@g.us",
"openTicket": "1",
"queueId": "0",
"body": "Mensagem de Grupo Flow"
};
let authorization = "{{connection_token}}";
// estrutura
try {
const response = await axios({
url: endpoint,
method: method,
headers: {
'Content-Type': 'application/json',
'Authorization': 'Bearer ' + authorization
},
data: payload,
maxBodyLength: Infinity
});
return response.data;
} catch (error) {
return "Algo deu errado: " + error.message;
}
N8N
Copie o código e cole em qualquer ponto do seu fluxo no N8N para adicionar o nó.
{
"meta": {
"instanceId": "9fa9daca05c0090113cca7c701b0ce40a3a913034a045b3177740db7d5f7726e"
},
"nodes": [
{
"parameters": {
"method": "POST",
"url": "=https://{{ $item(\"0\").$node[\"Credenciais\"].json[\"backend_url\"] }}/api/messages/whatsmeow/sendTextGroupPRO",
"sendHeaders": true,
"headerParameters": {
"parameters": [
{
"name": "Authorization",
"value": "={{ $item(\"0\").$node[\"Credenciais\"].json[\"token\"] }}"
}
]
},
"sendBody": true,
"specifyBody": "json",
"jsonBody": "={\n \"number\": \"{{ $item(\"0\").$node[\"Credenciais\"].json[\"grupo\"] }}\",\n \"openTicket\": \"1\",\n \"queueId\": \"0\",\n \"body\": \"Mensagem de Grupo N8N\"\n}",
"options": {}
},
"id": "58daaaa0-e2d0-46a1-8ca0-21802e2d9659",
"name": "Mensagem para Grupos",
"type": "n8n-nodes-base.httpRequest",
"typeVersion": 4.2,
"position": [
1380,
480
]
}
],
"connections": {},
"pinData": {}
}

## API Mensagem de Lista

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-de-lista/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem de Lista`
- ID: `17168`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendList`
- Paths detectados:
  - `/api/messages/sendList`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `buttonLabel`, `connections`, `description`, `headerParameters`, `id`, `instanceId`, `jsonBody`, `meta`, `method`, `name`, `nodes`, `number`, `openTicket`, `optionList`, `options`, `parameters`, `pinData`, `position`, `queueId`, `sendBody`, `sendHeaders`, `specifyBody`, `title`, `type`, `typeVersion`, `url`, `value`

### Resumo / excerpt

🧩 Envia uma mensagem com uma Lista de opções, para o usuário escolher uma resposta. – o Título será a resposta devolvida quando o lead escolher API: Básica Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/sendList Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “”, “body”: “Selecione a melhor opção:”, “optionList”: { “buttonLabel”: “Abrir […]

### Conteúdo integral extraído

🧩 Envia uma mensagem com uma Lista de opções , para o usuário escolher uma resposta.
– o Título será a resposta devolvida quando o lead escolher
API: Básica
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendList
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"body": "Selecione a melhor opção:",
"optionList": {
"buttonLabel": "Abrir lista de opções",
"options": [
{
"id": "1",
"title": "Título A",
"description": "Descrição A"
},
{
"id": "2",
"title": "Título B",
"description": "Descrição B"
}
]
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “body”: texto logo acima do botão.
➡️ “buttonLabel”: texto do botão que ao clicar exibe as opções da lista.
➡️ “options”: cada opção da lista, sendo que:
– id: define o id da opção
– title: título da opção
– description: descrição da opção
Adicione mais opções se desejar!
Modelos
API
Flowbuilder
N8N
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendList',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"body": "Selecione a melhor opção:",
"optionList": {
"buttonLabel": "Abrir lista de opções",
"options": [
{
"id": "1",
"title": "Título A",
"description": "Descrição A"
},
{
"id": "2",
"title": "Título B",
"description": "Descrição B"
}
]
}
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
FLOWBUILDER
Insira o código em um bloco de “Http Request / Code” do tipo REQUISIÇÃO .
Os trechos delimitados por {{...}}
são placeholders no formato Mustaches e não precisam ser alterados . Eles serão automaticamente substituídos pelos valores correspondentes no momento da execução.
// definir
let endpoint = "https://{{backendURL}}/api/messages/sendList";
let method = "POST";
let payload = {
"number": "{{number}}",
"openTicket": "1",
"queueId": "16",
"body": "Selecione a melhor opção:",
"optionList": {
"buttonLabel": "Abrir lista de opções",
"options": [
{
"id": "1",
"title": "Título A",
"description": "Descrição A"
},
{
"id": "2",
"title": "Título B",
"description": "Descrição B"
},
{
"id": "3",
"title": "Título C",
"description": "Descrição C"
}
]
}
};
let authorization = "{{connection_token}}";
// estrutura
try {
const response = await axios({
url: endpoint,
method: method,
headers: {
'Content-Type': 'application/json',
'Authorization': 'Bearer ' + authorization
},
data: payload,
maxBodyLength: Infinity
});
return response.data;
} catch (error) {
return "Algo deu errado: " + error.message;
}
N8N
Copie o código e cole em qualquer ponto do seu fluxo no N8N para adicionar o nó.
{
"meta": {
"instanceId": "9fa9daca05c0090113cca7c701b0ce40a3a913034a045b3177740db7d5f7726e"
},
"nodes": [
{
"parameters": {
"method": "POST",
"url": "=https://{{ $item(\"0\").$node[\"Credenciais\"].json[\"backend_url\"] }}/api/messages/sendList",
"sendHeaders": true,
"headerParameters": {
"parameters": [
{
"name": "Authorization",
"value": "={{ $item(\"0\").$node[\"Credenciais\"].json[\"token\"] }}"
}
]
},
"sendBody": true,
"specifyBody": "json",
"jsonBody": "={\n \"number\": \"{{ $item(\"0\").$node[\"Credenciais\"].json[\"celular\"] }}\",\n \"openTicket\": \"1\",\n \"queueId\": \"16\",\n \"body\": \"Selecione a melhor opção:\",\n \"optionList\": {\n \"buttonLabel\": \"Abrir lista de opções\",\n \"options\": [\n {\n \"id\": \"1\",\n \"title\": \"Título A\",\n \"description\": \"Descrição A\"\n },\n {\n \"id\": \"2\",\n \"title\": \"Título B\",\n \"description\": \"Descrição B\"\n },\n {\n \"id\": \"3\",\n \"title\": \"Título C\",\n \"description\": \"Descrição C\"\n }\n ]\n }\n}",
"options": {}
},
"id": "9e0daf1f-954c-426b-a2bd-d522fc65e2d1",
"name": "Mensagem de Lista",
"type": "n8n-nodes-base.httpRequest",
"typeVersion": 4.2,
"position": [
1380,
660
]
}
],
"connections": {},
"pinData": {}
}

## API Mensagem de Lista

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-de-lista-pro/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem de Lista`
- ID: `23863`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendListPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendListPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `ButtonText`, `Desc`, `List`, `RowId`, `TopText`, `body`, `desc`, `number`, `openTicket`, `title`

### Resumo / excerpt

🧩 Envia uma mensagem com uma Lista de opções, para o usuário escolher uma resposta. – o Título será a resposta devolvida quando o lead escolher API: Pro Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/whatsmeow/sendListPRO Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “”, “openTicket”: 1, “body”: { “Desc”: “Selecione a melhor opção:”, “ButtonText”: […]

### Conteúdo integral extraído

🧩 Envia uma mensagem com uma Lista de opções , para o usuário escolher uma resposta.
– o Título será a resposta devolvida quando o lead escolher
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendListPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"openTicket": 1,
"body": {
"Desc": "Selecione a melhor opção:",
"ButtonText": "Abrir lista de opções",
"TopText": "Escolha uma das opções",
"List": [
{
"RowId": "1",
"title": "Título A",
"desc": "Descrição A"
},
{
"RowId": "2",
"title": "Título B",
"desc": "Descrição B"
},
{
"RowId": "3",
"title": "Título C",
"desc": "Descrição C"
}
]
}
➡️ “ number ”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “ Desc ”: texto logo acima do botão.
➡️ “ ButtonText ”: texto do botão que ao clicar exibe as opções da lista.
➡️ “ TopText ”: texto logo acima das opções.
➡️ “ List ”: cada opção da lista, sendo que:
– RowId : define o id da opção
– title : título da opção
– desc : descrição da opção
Adicione mais opções se desejar!
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendListPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"openTicket": 1,
"body": {
"Desc": "Selecione a melhor opção:",
"ButtonText": "Abrir lista de opções",
"TopText": "Escolha uma das opções",
"List": [
{
"RowId": "1",
"title": "Título A",
"desc": "Descrição A"
},
{
"RowId": "2",
"title": "Título B",
"desc": "Descrição B"
},
{
"RowId": "3",
"title": "Título C",
"desc": "Descrição C"
}
]
}
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Oficial Mensagem de Lista

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-oficial-mensagem-de-lista/`
- Breadcrumb: `Principal > APIs > Mensagem > API Oficial Mensagem de Lista`
- ID: `28033`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendInteractive`
- Paths detectados:
  - `/api/messages/sendInteractive`
- Auth Bearer citada: `True`
- Campos JSON detectados: `action`, `body`, `button`, `description`, `footer`, `header`, `id`, `number`, `rows`, `sections`, `text`, `title`, `type`

### Resumo / excerpt

🧩 Envia uma mensagem com uma Lista de opções, estando com a Janela de Atendimento ao Cliente aberta, para o usuário escolher uma resposta. – o Título será a resposta devolvida quando o lead escolher API: Oficial Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/sendInteractive Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “”, […]

### Conteúdo integral extraído

🧩 Envia uma mensagem com uma Lista de opções , estando com a Janela de Atendimento ao Cliente aberta, para o usuário escolher uma resposta.
– o Título será a resposta devolvida quando o lead escolher
API: Oficial
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendInteractive
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"type": "list",
"header": {
"type": "text",
"text": "Texto do Header"
},
"body": {
"text": "Texto do Body"
},
"footer": {
"text": "Rodapé"
},
"action": {
"sections": [
{
"title": "Titulo da lista A",
"rows": [
{
"id": 1,
"title": "Linha 01 - lista A",
"description": "descricao 01 - lista A"
},
{
"id": 2,
"title": "Linha 02 - lista A",
"description": "descricao 02 - lista A"
}
]
},
{
"title": "Titulo da lista B",
"rows": [
{
"id": 3,
"title": "Linha 03 - lista B",
"description": "descricao 03 - lista B"
},
{
"id": 4,
"title": "Linha 04 - lista B",
"description": "descricao 04 - lista B"
}
]
}
],
"button": "Lista de opções"
}
➡️ “ number ”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “ type ”: list
➡️ “ header “:
– text : cabeçalho opcional
➡️ “ body “:
– text : digite sua mensagem (máximo de 1024 caracteres)
➡️ “ footer “:
– text : rodapé opcional
➡️ “ action ”:
– sections
–-> title : título da seção.
–-> rows :
–->>> id : id da opção.
–->>> title : título de opção.
–->>> description : descrição da opção.
Adicione mais seções e opções se desejar!
➡️ “ button ”: texto do botão que ao clicar exibe as opções da lista.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendInteractive',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"type": "list",
"header": {
"type": "text",
"text": "Texto do Header"
},
"body": {
"text": "Texto do Body"
},
"footer": {
"text": "Rodapé"
},
"action": {
"sections": [
{
"title": "Titulo da lista A",
"rows": [
{
"id": 1,
"title": "Linha 01 - lista A",
"description": "descricao 01 - lista A"
},
{
"id": 2,
"title": "Linha 02 - lista A",
"description": "descricao 02 - lista A"
}
]
},
{
"title": "Titulo da lista B",
"rows": [
{
"id": 3,
"title": "Linha 03 - lista B",
"description": "descricao 03 - lista B"
},
{
"id": 4,
"title": "Linha 04 - lista B",
"description": "descricao 04 - lista B"
}
]
}
],
"button": "Lista de opções"
}
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Mensagem via Flowbuilder

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-via-flowbuilder/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem via Flowbuilder`
- ID: `17192`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/flowbuilderStart`
- Paths detectados:
  - `/api/messages/flowbuilderStart`
- Auth Bearer citada: `True`
- Campos JSON detectados: `connections`, `headerParameters`, `id`, `instanceId`, `jsonBody`, `meta`, `method`, `name`, `nodes`, `number`, `options`, `parameters`, `pinData`, `position`, `queueId`, `sendBody`, `sendHeaders`, `specifyBody`, `type`, `typeVersion`, `url`, `value`

### Resumo / excerpt

The API “TodasInicia” initiates a flowbuilder flow passively, sending only text messages. It requires a POST request to the specified endpoint with authentication using a bearer token. The payload includes the recipient’s phone number and a queue ID. Upon completion, the lead can be transferred to an interactive flow.

### Conteúdo integral extraído

🧩 Inicia um fluxo do flowbuilder, de forma passiva, ou seja, sem interação do usuário.
Nessa fase inicial, o envio é somente para mensagens de texto.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/flowbuilderStart
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"queueId": "3"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “queueId”: ID da fila que está vinculada ao fluxo desejado.
📌 Atenção: ao chamar essa API, o ticket será transferido para o status Aguardando .
Modelos
API
Flowbuilder
N8N
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/flowbuilderStart',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"queueId": "3"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
FLOWBUILDER
Insira o código em um bloco de “Http Request / Code” do tipo REQUISIÇÃO .
Os trechos delimitados por {{...}}
são placeholders no formato Mustaches e não precisam ser alterados . Eles serão automaticamente substituídos pelos valores correspondentes no momento da execução.
// definir
let endpoint = "https://{{backendURL}}/api/messages/flowbuilderStart";
let method = "POST";
let payload = {
"number": "{{number}}",
"queueId": "3"
};
let authorization = "{{connection_token}}";
// estrutura
try {
const response = await axios({
url: endpoint,
method: method,
headers: {
'Content-Type': 'application/json',
'Authorization': 'Bearer ' + authorization
},
data: payload,
maxBodyLength: Infinity
});
return response.data;
} catch (error) {
return "Algo deu errado: " + error.message;
}
N8N
Copie o código e cole em qualquer ponto do seu fluxo no N8N para adicionar o nó.
{
"meta": {
"instanceId": "9fa9daca05c0090113cca7c701b0ce40a3a913034a045b3177740db7d5f7726e"
},
"nodes": [
{
"parameters": {
"method": "POST",
"url": "=https://{{ $item(\"0\").$node[\"Credenciais\"].json[\"backend_url\"] }}/api/messages/flowbuilderStart",
"sendHeaders": true,
"headerParameters": {
"parameters": [
{
"name": "Authorization",
"value": "={{ $item(\"0\").$node[\"Credenciais\"].json[\"token\"] }}"
}
]
},
"sendBody": true,
"specifyBody": "json",
"jsonBody": "={\n \"number\": \"{{ $item(\"0\").$node[\"Credenciais\"].json[\"celular\"] }}\",\n \"queueId\": \"3\"\n}",
"options": {}
},
"id": "e0b70b7a-8945-4204-a404-26c6f1f582fe",
"name": "Mensagem via Flowbuilder",
"type": "n8n-nodes-base.httpRequest",
"typeVersion": 4.2,
"position": [
1580,
-160
]
}
],
"connections": {},
"pinData": {}
}

## API Mensagem via Typebot

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-via-typebot/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem via Typebot`
- ID: `17194`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/typebotStart`
- Paths detectados:
  - `/api/messages/typebotStart`
- Auth Bearer citada: `True`
- Campos JSON detectados: `number`, `queueId`

### Resumo / excerpt

The API TodasInicia initiates a Typebot flow passively, without user interaction, sending only text messages. The queue must be properly linked to the desired flow. Use the provided endpoint to send POST requests with tools like cURL or integration libraries. Include necessary parameters such as number and queueId with the request.

### Conteúdo integral extraído

🧩 Inicia um fluxo de Typebot, de forma passiva, ou seja, sem interação do usuário.
A fila deve estar devidamente vinculada ao fluxo desejado.
Nessa fase inicial, o envio é somente para mensagens de texto.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/typebotStart
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"queueId": "50"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “queueId”: ID da fila que está vinculada ao fluxo desejado.
📌 Ao final do fluxo iniciado, você pode enviar o lead para outro fluxo, que então será interativo pois o lead será transferido para o status Aguardando .
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/typebotStart',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"queueId": "50"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Criar Agendamento

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-criar-agendamento/`
- Breadcrumb: `Principal > APIs > Mensagem > API Criar Agendamento`
- ID: `17196`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/schedules`
- Paths detectados:
  - `/api/schedules`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `contactId`, `openTicket`, `quantasVezes`, `queueId`, `repetir`, `repetirTodo`, `sendAt`, `userId`, `whatsappId`

### Resumo / excerpt

The Baileys API allows users to create scheduled messages for registered contacts. To utilize the API, send a POST request to the endpoint “https://[apidoc_backendurl]/api/schedules” with specific parameters like message body, scheduled time, contact ID, and more. Use the provided code snippet with tools like cURL for integration.

### Conteúdo integral extraído

🧩 Cria uma mensagem agendada , para um contato previamente cadastrado.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/schedules
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"body":"Teste de Agendamento",
"sendAt":"2023-12-17T22:00:00.000Z",
"contactId":"24294",
"userId":"34",
"openTicket":"0",
"queueId":"0",
"whatsappId":"2",
"repetir":"0", //0 = Não Repetir, 999 = Todo Dia (repetirTodo)
"repetirTodo":"0", //0 = Não Repetir, 999 = Aniversário
"quantasVezes":"0"
}
➡️ “body”: texto da mensagem agendada.
➡️ “sendAt”: data de envio no formato
ANO-MES-DIA(letra T)HORA:MINUTO
Ex: 2029-11-20T07:52
➡️ “contactId”: ID do contato.
➡️ “userId”: ID do usuário atendente.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção : para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “whatsappId”: ID da conexão remetente.
➡️ “repetir”:
– 0
= Não Repetir
– 999
= Todo dia
➡️ “repetirTodo”:
– 0
= Não Repetir
– 999
= Aniversário
➡️ “quantasVezes”: quantidade de vezes a mensagem será repetida
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/schedules',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"body":"Teste de Agendamento",
"sendAt":"2023-12-17T22:00:00.000Z",
"contactId":"24294",
"userId":"34",
"openTicket":"0",
"queueId":"0",
"whatsappId":"2",
"repetir":"0", //0 = Não Repetir, 999 = Todo Dia (repetirTodo)
"repetirTodo":"0", //0 = Não Repetir, 999 = Aniversário
"quantasVezes":"0"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Deletar Agendamento

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-deletar-agendamento/`
- Breadcrumb: `Principal > APIs > Mensagem > API Deletar Agendamento`
- ID: `17198`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/schedules/delete`
- Paths detectados:
  - `/api/schedules/delete`
- Auth Bearer citada: `True`
- Campos JSON detectados: `scheduleId`

### Resumo / excerpt

Baileys API allows users to delete a scheduled message by sending a POST request to the specified endpoint. The request should include the schedule ID of the message to be deleted. Users can utilize this functionality by integrating the provided code snippet into their HTTPS requests using tools like cURL or integration libraries.

### Conteúdo integral extraído

🧩 Deleta uma mensagem agendada via API .
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/schedules/delete
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"scheduleId":"55"
}
➡️ “scheduleId”: ID do agendamento realizado via API.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/schedules/delete',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"scheduleId":"55"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Contato

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-enviar-contato/`
- Breadcrumb: `Principal > APIs > Mensagem > API Enviar Contato`
- ID: `17266`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendContact`
- Paths detectados:
  - `/api/messages/sendContact`
- Auth Bearer citada: `True`
- Campos JSON detectados: `address`, `body`, `company`, `number`, `optionList`, `phone`

### Resumo / excerpt

Baileys API allows sending contact information to initiate a conversation. The endpoint for this POST request is “https://[apidoc_backendurl]/api/messages/sendContact”. Utilize the provided code snippet in HTTPS requests using tools like cURL or integration libraries, along with the necessary parameters for the contact information.

### Conteúdo integral extraído

🧩 Envia um cartão de contato para adicionar ou iniciar uma conversa.
API: Básica
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendContact
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"body": "Nome do contato",
"optionList": {
"phone": "5511888888888",
"company": "Empresa do contato",
"address": "Endereço do contato, 999"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “body”: Nome do contato.
➡️ “optionList”: dados extras sobre o contato:
– phone: telefone
– company: empresa
– address: endereço
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendContact',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"body": "Nome do contato",
"optionList": {
"phone": "5511888888888",
"company": "Empresa do contato",
"address": "Endereço do contato, 999"
}
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Obter Mensagens por Protocolo

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-obter-mensagens-por-protocolo/`
- Breadcrumb: `Principal > APIs > Mensagem > API Obter Mensagens por Protocolo`
- ID: `17244`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `GET`
- URLs detectadas:
  - `https://api.resolv.chat/api/tickets/messages/6126`
  - `https://api.resolv.chat/api/tickets/messages/{protocol}`
- Paths detectados:
  - `/api/tickets/messages/`
  - `/api/tickets/messages/6126`
- Auth Bearer citada: `True`
- Campos JSON detectados: `protocol`

### Resumo / excerpt

The Baileys API retrieves all messages from a closed or finished protocol. The endpoint for this GET request is https://[apidoc_backendurl]/api/tickets/messages/6126. To use the API, ensure HTTPS requests are made using tools like cURL with appropriate headers and authorization tokens.

### Conteúdo integral extraído

🧩 Retorna todas as mensagens de um protocolo (se esse estiver encerrado / finalizado).
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/tickets/messages/{protocol}
Método
GET
Autenticação
Bearer {seutokenaqui}
Payload
{
"protocol":"6126"
}
➡️ “protocol”: ID do protocolo.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/tickets/messages/6126',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'GET',
CURLOPT_POSTFIELDS =>'{
"protocol":"6126"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Obter Mensagens Template Meta

- URL: `https://help.resolv.chat/principal/apis/mensagem/api-obter-mensagens-template-meta/`
- Breadcrumb: `Principal > APIs > Mensagem > API Obter Mensagens Template Meta`
- ID: `28646`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `GET`
- URLs detectadas:
  - `https://api.resolv.chat/api/whatsapptemplates`
- Paths detectados:
  - `/api/whatsapptemplates`
- Auth Bearer citada: `True`

### Resumo / excerpt

🧩 Obter lista das Mensagens Templates cadastradas na META. API: Oficial Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/whatsapptemplates Método GET Autenticação Bearer {seutokenaqui} Payload // sem payload ➡️ sem payload APIUtilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração. ‘https:///api/whatsapptemplates’, CURLOPT_RETURNTRANSFER => true, CURLOPT_ENCODING => ”, CURLOPT_MAXREDIRS => […]

### Conteúdo integral extraído

🧩 Obter lista das Mensagens Templates cadastradas na META .
API: Oficial
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/whatsapptemplates
Método
GET
Autenticação
Bearer {seutokenaqui}
Payload
// sem payload
➡️ sem payload
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/whatsapptemplates',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'GET',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
