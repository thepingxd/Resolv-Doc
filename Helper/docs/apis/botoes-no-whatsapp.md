# APIs — Botões no WhatsApp

Documentos nesta seção: **13**

## Índice

- **Botões no WhatsApp** — Método: `—` — Endpoint/URL: `—`
- *** Pré-Requisitos Botões** — Método: `—` — Endpoint/URL: `—`
- **API Botão Carrossel** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendCarousel`
- **API Botão Copia e Cola** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendCopyPaste`
- **API Botão Copia e Cola** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO`
- **API Botão URL** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendURLBTN`
- **API Botão URL** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO`
- **API Oficial Botão URL** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendCTAURL`
- **API Botão Quick Reply** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendBTN2`
- **API Botão Quick Reply** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO`
- **API Oficial Botão Quick Reply** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/sendInteractive`
- **API Botão Ligação** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO`
- **API Botão Pix** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO`

## Botões no WhatsApp

- URL: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp`
- ID: `15166`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Resumo / excerpt

Os botões no WhatsApp são uma funcionalidade interativa que permitem que as empresas tornem suas interações mais simples e ágeis, proporcionando uma experiência mais intuitiva para os usuários. Por que usar botões no WhatsApp? Agilidade: Evitam que o cliente precise digitar manualmente, reduzindo erros e economizando tempo. Personalização: Oferecem uma comunicação mais direcionada e relevante. Engajamento: […]

### Conteúdo integral extraído

Os botões no WhatsApp são uma funcionalidade interativa que permitem que as empresas tornem suas interações mais simples e ágeis, proporcionando uma experiência mais intuitiva para os usuários.
Por que usar botões no WhatsApp?
Agilidade: Evitam que o cliente precise digitar manualmente, reduzindo erros e economizando tempo.
Personalização: Oferecem uma comunicação mais direcionada e relevante.
Engajamento: Tornam a interação mais dinâmica e atrativa.
Esses botões são ideais para automatizar processos, melhorar o atendimento ao cliente e impulsionar vendas, especialmente quando integrados com chatbots ou sistemas de CRM.
Aqui estão os principais tipos de botões e como funcionam:
Botão Copia e Cola
Permite que o usuário copie um texto predefinido com um único clique.
Exemplo: Cupons de Desconto, Código Pix, etc
Botão URL
Redirecionam os usuários para uma página da web específica
Botão Quick Reply
Permitem que os clientes escolham uma das opções pré-definidas pelo remetente. Quando clicados, a escolha do usuário é enviada como uma mensagem de texto

## * Pré-Requisitos Botões

- URL: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/pre-requisitos-botoes/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > * Pré-Requisitos Botões`
- ID: `15188`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Resumo / excerpt

Defina um token na conexão Baileys em Configurações Empresa Api Não Oficial. Ative a Api Externa e os Botões (Baileys) em Configurações Planos. Os passos devem ser realizados pela equipe da empresa. O token é uma chave de acesso para controlar a conexão via APIs de forma personalizada e única.

### Conteúdo integral extraído

Pré-requisitos
Definir um Token na Conexão ( tutorial aqui )
Setar Básica ou Pro em
Configurações Empresa Api Não Oficial
*
Ativar Api Externa e os Botões em
Configurações Planos
*
* Os passos 2 e 3 devem ser realizados pela nossa equipe da Resolv Chat.
Entre em contato com nosso Suporte.

## API Botão Carrossel

- URL: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/api-botao-carrossel/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão Carrossel`
- ID: `28491`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendCarousel`
- Paths detectados:
  - `/api/messages/whatsmeow/sendCarousel`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `buttons`, `cards`, `footer`, `id`, `imageUrl`, `number`, `openTicket`, `queueId`, `text`, `title`

### Resumo / excerpt

🧩 A API de botões Carrossel permite o envio de um Carrossel de Imagens acompanhadas por texto e botões de ação. API: Pro Verifique aqui os Pré-Requisitos para utilizar Botões Endpoint https:///api/messages/whatsmeow/sendCarousel Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “”, “openTicket”: “0”, “queueId”: 0, “cards”: [ { “title”: “Produto 1”, “body”: “Descrição do produto”, “footer”: […]

### Conteúdo integral extraído

🧩 A API de botões Carrossel permite o envio de um Carrossel de Imagens acompanhadas por texto e botões de ação.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar Botões
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendCarousel
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"openTicket": "0",
"queueId": 0,
"cards": [
{
"title": "Produto 1",
"body": "Descrição do produto",
"footer": "R$ 99,90",
"imageUrl": "https://picsum.photos/400/400",
"buttons": [
{"id": "comprar_1", "text": "Comprar"},
{"id": "info_1", "text": "Mais info"}
]
},
{
"title": "Produto 2",
"body": "Outro produto incrível",
"footer": "R$ 149,90",
"imageUrl": "https://picsum.photos/401/401",
"buttons": [
{"id": "comprar_2", "text": "Comprar"}
]
}
]
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números)
➡️ “openTicket”:
– “0” Não abre ticket
– “1” Abre Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
“queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “cards”: array de cards
“title”: título do card que aparece na resposta do botão
“body”: texto abaixo da imagem do card.
“footer”: texto de rodapé.
“imageUrl”: url da imagem pro card.
“buttons”: array de botões.
-> id: retorno
-> text: texto do botão
📌 Adicione mais botões ao card se desejar.
📌 É possível ter um carrossel com até 10 cards.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendCarousel',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"openTicket": 0,
"body" : [
{
"number": "5511956622626",
"openTicket": "0",
"queueId": 0,
"cards": [
{
"title": "Produto 1",
"body": "Descrição do produto",
"footer": "R$ 99,90",
"imageUrl": "https://picsum.photos/400/400",
"buttons": [
{"id": "comprar_1", "text": "Comprar"},
{"id": "info_1", "text": "Mais info"}
]
},
{
"title": "Produto 2",
"body": "Outro produto incrível",
"footer": "R$ 149,90",
"imageUrl": "https://picsum.photos/401/401",
"buttons": [
{"id": "comprar_2", "text": "Comprar"}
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

## API Botão Copia e Cola

- URL: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/botao-copia-e-cola-api/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão Copia e Cola`
- ID: `15271`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendCopyPaste`
- Paths detectados:
  - `/api/messages/sendCopyPaste`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `connections`, `customData`, `headerParameters`, `id`, `instanceId`, `jsonBody`, `mensagem`, `meta`, `method`, `name`, `nodes`, `number`, `options`, `parameters`, `params`, `pinData`, `position`, `sendBody`, `sendHeaders`, `specifyBody`, `ticket`, `type`, `typeVersion`, `url`, `value`

### Resumo / excerpt

BaileysA API de botões Copia e Cola permite enviar mensagens com botões para que os usuários copiem um texto predefinido com um único clique, ideal para Cupons de Desconto, Código Pix, Links, etc. O endpoint é acessível em https://{BACKEND_URL}/api/messages/sendCopyPaste com campos editáveis para integração.

### Conteúdo integral extraído

🧩 A API de botão Copia e Cola permite o envio de uma mensagem com botão para que o usuário copie um texto predefinido com um único clique. Ótimo para Cupons de Desconto, Código Pix, Links, etc
API: Baileys
Verifique aqui os Pré-Requisitos para utilizar Botões
Endpoint
https://api.resolv.chat/api/messages/sendCopyPaste
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"customData": {
"body": "Segue o nosso pix",
"name": "cta_copy",
"params": "{\\"display_text\\":\\"Copiar Pix\\",\\"id\\":\\"6deb1c2f-7863-45eb-8b11-17a8f8131288\\",\\"copy_code\\":\\"meupix@gmail.com\\",\\"disabled\\":false}"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números)
➡️ “body”: texto antes do botão
➡️ “name”: cta_copy
➡️ “params”:
– display_text: texto do botão
– id: qualquer id
– copy_code: texto que será copiado
– disabled: false
Abaixo estão os campos editáveis deste endpoint. Preencha o formulário, copie o código gerado e utilize-o no local apropriado para a sua integração.
URL do backend (menu API
)
Apagar URL [x]
Token da conexão (menu Conexões
)
Apagar Token [x]
Número de telefone do destinatário no formato internacional (ex: 5511999999999
)
O número deve conter entre 10 e 15 dígitos e estar no formato internacional.
Texto da mensagem a ser enviada (ex: Pague com Pix
)
Texto exibido no botão de cópia (ex: Copiar Pix
)
Texto que será copiado ao clicar no botão (ex: 00011122244
)
API
Flowbuilder
N8N
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
Os trechos entre {...}
devem ser ajustados manualmente ou preenchidos através dos formulários disponíveis acima.
'https://{BACKEND_URL}/api/messages/sendCopyPaste',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "{number}",
"customData": {
"body": "{mensagem}",
"name": "cta_copy",
"params": "{\\"display_text\\":\\"{texto_do_botao_copiar}\\",\\"id\\":\\"6deb1c2f-7863-45eb-8b11-17a8f8131288\\",\\"copy_code\\":\\"{texto_copiado}\\",\\"disabled\\":false}"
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
?>
FLOWBUILDER
Insira o código em um bloco de “Http Request / Code” do tipo REQUISIÇÃO .
Os trechos delimitados por {{...}}
são placeholders no formato Mustaches e não precisam ser alterados . Eles serão automaticamente substituídos pelos valores correspondentes no momento da execução.
Os trechos entre {...}
devem ser ajustados manualmente ou preenchidos através dos formulários disponíveis acima.
let data = JSON.stringify({
"number": "{{number}}",
"customData": {
"body": "{mensagem}",
"name": "cta_copy",
"params": "{\"display_text\":\"{texto_do_botao_copiar}\",\"id\":\"6deb1c2f-7863-45eb-8b11-17a8f8131288\",\"copy_code\":\"{texto_copiado}\",\"disabled\":false}"
}
});
let config = {
method: 'post',
maxBodyLength: Infinity,
url: 'https://{{backendURL}}/api/messages/sendCopyPaste',
headers: {
'Content-Type': 'application/json',
'Authorization': 'Bearer {{connection_token}}'
},
data : data
};
axios.request(config)
.then((response) => {
console.log(JSON.stringify(response.data));
})
.catch((error) => {
console.log(error);
});
N8N
Copie o código e cole em qualquer ponto do seu fluxo no N8N para adicionar o nó.
Os trechos entre {...}
devem ser ajustados manualmente ou preenchidos através dos formulários disponíveis acima.
{
"meta": {
"instanceId": "9587d195c3fa7d1dba9131bb83058d7e6c57a07d7ef73b55d61bcf7eaf540fb8"
},
"nodes": [
{
"parameters": {
"method": "POST",
"url": "=https://{BACKEND_URL}/api/messages/sendCopyPaste",
"sendHeaders": true,
"headerParameters": {
"parameters": [
{
"name": "Authorization",
"value": "={seutokenaqui}"
}
]
},
"sendBody": true,
"specifyBody": "json",
"jsonBody": "={\n \"number\": \"{number}\",\n \"customData\": {\n \"body\": \"{mensagem}\",\n \"name\": \"cta_copy\",\n \"params\": \"{\\\"display_text\\\":\\\"{texto_do_botao_copiar}\\\",\\\"id\\\":\\\"6deb1c2f-7863-45eb-8b11-17a8f8131288\\\",\\\"copy_code\\\":\\\"{texto_copiado}\\\",\\\"disabled\\\":false}\"\n }\n}",
"options": {}
},
"id": "1a909bec-95de-40e8-9e59-c614600e2a69",
"name": "Botão Copia e Cola",
"type": "n8n-nodes-base.httpRequest",
"typeVersion": 4.2,
"position": [
560,
360
]
}
],
"connections": {},
"pinData": {}
}
Retorno de API (Payload de Resposta)
Exemplo de retorno do envio de botão Copia e Cola:
{
"mensagem": "Mensagem enviada SEM TICKET",
"ticket": null
}

## API Botão Copia e Cola

- URL: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/api-botao-copia-e-cola-pro/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão Copia e Cola`
- ID: `22771`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendButtonsPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `buttons`, `code`, `footer`, `openTicket`, `phone`, `text`, `title`, `type`

### Resumo / excerpt

🧩 A API de botões Copia e Cola permite o envio de uma mensagem com até 3 botões para que o usuário copie um texto predefinido com um único clique. Ótimo para Cupons de Desconto, Código Pix, Links, etc API: Pro Verifique aqui os Pré-Requisitos para utilizar Botões Endpoint https:///api/messages/whatsmeow/sendButtonsPRO Método POST Autenticação Bearer {seutokenaqui} Payload […]

### Conteúdo integral extraído

🧩 A API de botões Copia e Cola permite o envio de uma mensagem com até 3 botões para que o usuário copie um texto predefinido com um único clique. Ótimo para Cupons de Desconto, Código Pix, Links, etc
API : Pro
Verifique aqui os Pré-Requisitos para utilizar Botões
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"openTicket": 0,
"body" : [
{
"phone": "5511956622626",
"title": "Seu cupom exclusivo",
"body": "Escolha um Cupom conforme seu pedido",
"footer": "Oferta válida até hoje",
"buttons": [
{
"type": "copy",
"text": "10% em compras até R$ 100",
"code": "CUPOM10"
},
{
"type": "copy",
"text": "20% em compras até R$ 200",
"code": "CUPOM20"
},
{
"type": "copy",
"text": "30% em compras até R$ 300",
"code": "CUPOM30"
}
]
}
]
}
➡️ “openTicket”:
– “0” Não abre ticket
– “1” Abre Ticket
➡️ “phone”: telefone do destinatário no formato ddi ddd numero (somente números)
➡️ “title”: texto do título
➡️ “body”: texto principal
➡️ “footer”: texto do rodapé
➡️ “buttons”:
– type: copy
– text: texto do botão
– code: texto copiado após o clique
📌 Opcional repetir até 3 botões.
📌 É possível combinar botões type “call”, “url” e “copy” no mesmo envio.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"openTicket": 0,
"body" : [
{
"phone": "5511956622626",
"title": "Seu cupom exclusivo",
"body": "Escolha um Cupom conforme seu pedido",
"footer": "Oferta válida até hoje",
"buttons": [
{
"type": "copy",
"text": "10% em compras até R$ 100",
"code": "CUPOM10"
},
{
"type": "copy",
"text": "20% em compras até R$ 200",
"code": "CUPOM20"
},
{
"type": "copy",
"text": "30% em compras até R$ 300",
"code": "CUPOM30"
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

## API Botão URL

- URL: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/botao-url-api/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão URL`
- ID: `15273`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendURLBTN`
- Paths detectados:
  - `/api/messages/sendURLBTN`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `connections`, `customData`, `headerParameters`, `id`, `instanceId`, `jsonBody`, `mensagem`, `meta`, `method`, `name`, `nodes`, `number`, `options`, `parameters`, `params`, `pinData`, `position`, `sendBody`, `sendHeaders`, `specifyBody`, `ticket`, `type`, `typeVersion`, `url`, `value`

### Resumo / excerpt

The BaileysA API for sending URL buttons redirects users to specific web pages. To integrate, fill out editable fields like backend URL, connection token, recipient’s international phone number, message text, button display text, and destination URL. The generated code can be used in HTTPS requests with tools like cURL or integration libraries.

### Conteúdo integral extraído

🧩 A API de botão URL permite o envio de um botão que redireciona o usuário para uma página da web específica.
API: Baileys
Verifique aqui os Pré-Requisitos para utilizar Botões
Endpoint
https://api.resolv.chat/api/messages/sendURLBTN
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"customData": {
"body": "Segue o nosso site",
"name": "cta_url",
"params": "{\\"display_text\\":\\"Acessar\\",\\"id\\":\\"7863-45eb-8b11-17a8f8132388\\",\\"url\\":\\"http://meusite.com.br\\",\\"disabled\\":false}"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números)
➡️ “body”: texto antes do botão
➡️ “name”: cta_url
➡️ “params”:
– display_text: texto do botão
– id: qualquer id
– url: link do botão
– disabled: false
Abaixo estão os campos editáveis deste endpoint. Preencha o formulário, copie o código gerado e utilize-o no local apropriado para a sua integração.
URL do backend (menu API
)
Apagar URL [x]
Token da conexão (menu Conexões
)
Apagar Token [x]
Número de telefone do destinatário no formato internacional (ex: 5511999999999
)
O número deve conter entre 10 e 15 dígitos e estar no formato internacional.
Texto da mensagem a ser enviada (ex: Veja nosso cardápio
)
Texto exibido no botão (ex: Acessar Menu
)
Link Url destino (ex: https://meulink.com.br
)
API
Flowbuilder
N8N
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
Os trechos entre {...}
devem ser ajustados manualmente ou preenchidos através dos formulários disponíveis acima.
'https://{BACKEND_URL}/api/messages/sendURLBTN',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "{number}",
"customData": {
"body": "{mensagem}",
"name": "cta_url",
"params": "{\\"display_text\\":\\"{texto_do_botao}\\",\\"id\\":\\"7863-45eb-8b11-17a8f8132388\\",\\"url\\":\\"{texto_link}\\",\\"disabled\\":false}"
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
?>
FLOWBUILDER
Insira o código em um bloco de “Http Request / Code” do tipo REQUISIÇÃO .
Os trechos delimitados por {{...}}
são placeholders no formato Mustaches e não precisam ser alterados . Eles serão automaticamente substituídos pelos valores correspondentes no momento da execução.
Os trechos entre {...}
devem ser ajustados manualmente ou preenchidos através dos formulários disponíveis acima.
let data = JSON.stringify({
"number": "{{number}}",
"customData": {
"body": "{mensagem}",
"name": "cta_url",
"params": "{\"display_text\":\"{texto_do_botao}\",\"id\":\"6deb1c2f-7863-45eb-8b11-17a8f8131288\",\"url\":\"{texto_link}\",\"disabled\":false}"
}
});
let config = {
method: 'post',
maxBodyLength: Infinity,
url: 'https://{{backendURL}}/api/messages/sendURLBTN',
headers: {
'Content-Type': 'application/json',
'Authorization': 'Bearer {{connection_token}}'
},
data : data
};
axios.request(config)
.then((response) => {
console.log(JSON.stringify(response.data));
})
.catch((error) => {
console.log(error);
});
N8N
Copie o código e cole em qualquer ponto do seu fluxo no N8N para adicionar o nó.
Os trechos entre {...}
devem ser ajustados manualmente ou preenchidos através dos formulários disponíveis acima.
{
"meta": {
"instanceId": "9587d195c3fa7d1dba9131bb83058d7e6c57a07d7ef73b55d61bcf7eaf540fb8"
},
"nodes": [
{
"parameters": {
"method": "POST",
"url": "=https://{BACKEND_URL}/api/messages/sendURLBTN",
"sendHeaders": true,
"headerParameters": {
"parameters": [
{
"name": "Authorization",
"value": "={seutokenaqui}"
}
]
},
"sendBody": true,
"specifyBody": "json",
"jsonBody": "={\n \"number\": \"{number}\",\n \"customData\": {\n \"body\": \"{mensagem}\",\n \"name\": \"cta_url\",\n \"params\": \"{\\\"display_text\\\":\\\"{texto_do_botao}\\\",\\\"id\\\":\\\"7863-45eb-8b11-17a8f8132388\\\",\\\"url\\\":\\\"{texto_link}\\\",\\\"disabled\\\":false}\"\n }\n}",
"options": {}
},
"id": "6ba1f45d-0ba7-4f46-84b7-5f5ec9a5fca1",
"name": "Botão URL",
"type": "n8n-nodes-base.httpRequest",
"typeVersion": 4.2,
"position": [
600,
320
]
}
],
"connections": {},
"pinData": {}
}
Retorno de API (Payload de Resposta)
Exemplo de retorno do envio de botão URL:
{
"mensagem": "Mensagem enviada SEM TICKET",
"ticket": null
}

## API Botão URL

- URL: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/api-botao-url-pro/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão URL`
- ID: `22765`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendButtonsPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `buttons`, `footer`, `openTicket`, `phone`, `text`, `title`, `type`, `url`

### Resumo / excerpt

🧩 A API de botões URL permite o envio de até 3 botões URL que redireciona o usuário para uma página da web específica. API: Pro Verifique aqui os Pré-Requisitos para utilizar Botões Endpoint https:///api/messages/whatsmeow/sendButtonsPRO Método POST Autenticação Bearer {seutokenaqui} Payload { “openTicket”: 0, “body” : [ { “phone”: “”, “title”: “Visite nosso site”, “body”: “Conheça […]

### Conteúdo integral extraído

🧩 A API de botões URL permite o envio de até 3 botões URL que redireciona o usuário para uma página da web específica.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar Botões
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"openTicket": 0,
"body" : [
{
"phone": "5511956622626",
"title": "Visite nosso site",
"body": "Conheça nossos Serviços",
"footer": "Teste de botão URL",
"buttons": [
{
"type": "url",
"text": "Produtos",
"url": "https://www.meusite.com.br/produtos"
},
{
"type": "url",
"text": "Infoprodutos",
"url": "https://www.meusite.com.br/infoprodutos"
},
{
"type": "url",
"text": "Consultoria",
"url": "https://www.meusite.com.br/consultoria"
}
]
}
]
}
➡️ “openTicket”:
– “0” Não abre ticket
– “1” Abre Ticket
➡️ “phone”: telefone do destinatário no formato ddi ddd numero (somente números)
➡️ “title”: texto do título
➡️ “body”: texto principal
➡️ “footer”: texto do rodapé
➡️ “buttons”:
– type: url
– text: texto do botão
– url: link do destino
📌 Opcional repetir até 3 botões.
📌 É possível combinar botões type “call”, “url” e “copy” no mesmo envio.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"openTicket": 0,
"body" : [
{
"phone": "5511956622626",
"title": "Visite nosso site",
"body": "Conheça nossos Serviços",
"footer": "Teste de botão URL",
"buttons": [
{
"type": "url",
"text": "Produtos",
"url": "https://www.meusite.com.br/produtos"
},
{
"type": "url",
"text": "Infoprodutos",
"url": "https://www.meusite.com.br/infoprodutos"
},
{
"type": "url",
"text": "Consultoria",
"url": "https://www.meusite.com.br/consultoria"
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

## API Oficial Botão URL

- URL: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/api-oficial-botao-url/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Oficial Botão URL`
- ID: `28001`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendCTAURL`
- Paths detectados:
  - `/api/messages/sendCTAURL`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `displayText`, `footer`, `header`, `number`, `text`, `type`, `url`

### Resumo / excerpt

🧩 A API de botão URL permite o envio de um botão, estando com a Janela de Atendimento ao Cliente aberta, que redireciona o usuário para uma página da web específica. API: Oficial Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/sendCTAURL Método POST Autenticação Bearer {seutokenaqui} Payload { “number”: “”, “type”: “button”, “header”: { […]

### Conteúdo integral extraído

🧩 A API de botão URL permite o envio de um botão, estando com a Janela de Atendimento ao Cliente aberta , que redireciona o usuário para uma página da web específica.
API: Oficial
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendCTAURL
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"type": "button",
"header": {
"type": "text",
"text": "Opcional (pode ser texto, imagem, vídeo ou documento)"
},
"body": {
"text": "Confira nosso catálogo completo com todos os produtos disponíveis e escolha o que mais combina com você!"
},
"footer": {
"text": "Rodapé opcional"
},
"displayText": "Visitar Site",
"url": "https://www.meusite.com.br/produtos"
}
➡️ “ number “: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “ type “: button
➡️ “ header ” (opcional): pode ser text
, image
, video
ou document
💬 exemplo texto
“header”: {
“type”: “text”,
“text”: “Meu cabeçalho Opcional”
}
📸 exemplo imagem
“header”: {
“type” : “image” ,
“image” : {
“link” : “https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883”
}
🎵 exemplo áudio
// a Meta não tem suporte a Áudio no cabeçalho
🎥 exemplo vídeo
“header”: {
“type”: “video”,
“video” : {
“link” : “https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4”
}
📄 exemplo documento
“header”: {
“type”: “document”,
“document”: {
“link”: “https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf”,
“filename”: “livro.pdf”
}
➡️ “ body “:
– text : digite sua mensagem (máximo de 1024 caracteres)
➡️ “ footer “:
– text : rodapé opcional
➡️ “ displayText “: texto do botão.
➡️ “ url “: url do botão.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendCTAURL',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"type": "button",
"header": {
"type": "text",
"text": "Opcional (pode ser texto, imagem, vídeo ou documento)"
},
"body": {
"text": "Confira nosso catálogo completo com todos os produtos disponíveis e escolha o que mais combina com você!"
},
"footer": {
"text": "Rodapé opcional"
},
"displayText": "Visitar Site",
"url": "https://www.meusite.com.br/produtos"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Botão Quick Reply

- URL: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/botao-quick-reply-api/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão Quick Reply`
- ID: `15275`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendBTN2`
- Paths detectados:
  - `/api/messages/sendBTN2`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `connections`, `customData`, `headerParameters`, `id`, `instanceId`, `jsonBody`, `mensagem`, `meta`, `method`, `name`, `nameb`, `nodes`, `number`, `options`, `parameters`, `params`, `paramsb`, `pinData`, `position`, `sendBody`, `sendHeaders`, `specifyBody`, `ticket`, `type`, `typeVersion`, `url`, `value`

### Resumo / excerpt

BaileysA API de botões Quick Reply permite interações com 2 opções definidas, enviando a escolha do usuário como mensagem de texto. O endpoint permite configurar a URL do backend, token de conexão, número do destinatário e textos dos botões. O código gerado deve ser utilizado para integração via cURL ou bibliotecas de integração.

### Conteúdo integral extraído

🧩 A API de botões Quick Reply permite o envio de mensagens interativas com 2 botões, oferecendo aos clientes a possibilidade de escolher entre opções definidas previamente pelo remetente. A escolha do usuário é enviada como uma mensagem de texto.
API: Baileys
Verifique aqui os Pré-Requisitos para utilizar Botões
Endpoint
https://api.resolv.chat/api/messages/sendBTN2
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"customData": {
"body": "Escolha uma opção",
"name": "quick_reply",
"params": "{\\"display_text\\":\\"Opção A\\",\\"id\\":\\"id_botao_A\\",\\"disabled\\":false}",
"nameb": "quick_reply",
"paramsb": "{\\"display_text\\":\\"Opção B\\",\\"id\\":\\"id_botao_B\\",\\"disabled\\":false}"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números)
➡️ “body”: texto antes do botões
➡️ “name”: quick_reply
➡️ “params”:
– display_text: texto do botão A
– id: ID para o botão A
– disabled: false
➡️ “nameb”: quick_reply
➡️ “paramsb”:
– display_text: texto do botão B
– id: ID para o botão B
– disabled: false
Abaixo estão os campos editáveis deste endpoint. Preencha o formulário, copie o código gerado e utilize-o no local apropriado para a sua integração.
URL do backend (menu API
)
Apagar URL [x]
Token da conexão (menu Conexões
)
Apagar Token [x]
Número de telefone do destinatário no formato internacional (ex: 5511999999999
)
O número deve conter entre 10 e 15 dígitos e estar no formato internacional.
Texto da mensagem a ser enviada (ex: Olá, escolha uma opção:
)
Texto exibido no botão A (ex: Opção 1
)
ID do botão A (ex: botao1
)
Texto exibido no botão B (ex: Opção 2
)
ID do botão B (ex: botao2
)
API
Flowbuilder
N8N
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
Os trechos entre {...}
devem ser ajustados manualmente ou preenchidos através dos formulários disponíveis acima.
'https://{BACKEND_URL}/api/messages/sendBTN2',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "{number}",
"customData": {
"body": "{mensagem}",
"name": "quick_reply",
"params": "{\\"display_text\\":\\"{texto_botao_A}\\",\\"id\\":\\"{id_botao_A}\\",\\"disabled\\":false}",
"nameb": "quick_reply",
"paramsb": "{\\"display_text\\":\\"{texto_botao_B}\\",\\"id\\":\\"{id_botao_B}\\",\\"disabled\\":false}"
}
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}'
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
?>
FLOWBUILDER
Insira o código em um bloco de “Http Request / Code” do tipo MENU .
Os trechos delimitados por {{...}}
são placeholders no formato Mustaches e não precisam ser alterados . Eles serão automaticamente substituídos pelos valores correspondentes no momento da execução.
Os trechos entre {...}
devem ser ajustados manualmente ou preenchidos através dos formulários disponíveis acima.
let data = JSON.stringify({
"number": "{{number}}",
"customData": {
"body": "{mensagem}",
"name": "quick_reply",
"params": "{\"display_text\":\"{texto_botao_A}\",\"id\":\"{id_botao_A}\",\"disabled\":false}",
"nameb": "quick_reply",
"paramsb": "{\"display_text\":\"{texto_botao_B}\",\"id\":\"{id_botao_B}\",\"disabled\":false}"
}
});
let config = {
method: 'post',
maxBodyLength: Infinity,
url: 'https://{{backendURL}}/api/messages/sendBTN2',
headers: {
'Content-Type': 'application/json',
'Authorization': 'Bearer {{connection_token}}'
},
data : data
};
axios.request(config)
.then((response) => {
console.log(JSON.stringify(response.data));
})
.catch((error) => {
console.log(error);
});
N8N
Copie o código e cole em qualquer ponto do seu fluxo no N8N para adicionar o nó.
Os trechos entre {...}
devem ser ajustados manualmente ou preenchidos através dos formulários disponíveis acima.
{
"meta": {
"instanceId": "9587d195c3fa7d1dba9131bb83058d7e6c57a07d7ef73b55d61bcf7eaf540fb8"
},
"nodes": [
{
"parameters": {
"method": "POST",
"url": "=https://{BACKEND_URL}/api/messages/sendBTN2",
"sendHeaders": true,
"headerParameters": {
"parameters": [
{
"name": "Authorization",
"value": "={seutokenaqui}"
}
]
},
"sendBody": true,
"specifyBody": "json",
"jsonBody": "={\n \"number\": \"{number}\",\n \"customData\": {\n \"body\": \"{mensagem}\",\n \"name\": \"quick_reply\",\n \"params\": \"{\\\"display_text\\\":\\\"{texto_botao_A}\\\",\\\"id\\\":\\\"{id_botao_A}\\\",\\\"disabled\\\":false}\",\n \"nameb\": \"quick_reply\",\n \"paramsb\": \"{\\\"display_text\\\":\\\"{texto_botao_B}\\\",\\\"id\\\":\\\"{id_botao_B}\\\",\\\"disabled\\\":false}\"\n }\n}",
"options": {}
},
"id": "e31bc15d-1a3b-4b2f-9970-060ffbb69513",
"name": "Botão Quick Reply",
"type": "n8n-nodes-base.httpRequest",
"typeVersion": 4.2,
"position": [
580,
340
]
}
],
"connections": {},
"pinData": {}
}
Retorno de API (Payload de Resposta)
Exemplo de retorno do envio de botão quick reply:
{
"mensagem": "Mensagem enviada SEM TICKET",
"ticket": null
}

## API Botão Quick Reply

- URL: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/api-botao-quick-reply-pro/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão Quick Reply`
- ID: `22709`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendButtonsPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `buttons`, `footer`, `id`, `openTicket`, `phone`, `text`, `title`, `type`

### Resumo / excerpt

🧩 A API de botões Quick Reply permite o envio de mensagens interativas com até 3 botões, oferecendo aos clientes a possibilidade de escolher entre opções definidas previamente pelo remetente. A escolha do usuário é enviada como uma mensagem de texto. API: Pro Verifique aqui os Pré-Requisitos para utilizar Botões Endpoint https:///api/messages/whatsmeow/sendButtonsPRO Método POST Autenticação Bearer […]

### Conteúdo integral extraído

🧩 A API de botões Quick Reply permite o envio de mensagens interativas com até 3 botões, oferecendo aos clientes a possibilidade de escolher entre opções definidas previamente pelo remetente. A escolha do usuário é enviada como uma mensagem de texto.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar Botões
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"openTicket": 0,
"body" : [
{
"phone": "5511956622626",
"title": "Escolha uma opção",
"body": "Clique em uma das opções abaixo:",
"footer": "Teste de Quick Reply",
"buttons": [
{
"type": "quick_reply",
"text": "Sim",
"id": "opcao_sim"
},
{
"type": "quick_reply",
"text": "Não",
"id": "opcao_nao"
},
{
"type": "quick_reply",
"text": "Talvez",
"id": "opcao_talvez"
}
]
}
]
}
➡️ “openTicket”:
– “0” Não abre ticket
– “1” Abre Ticket
➡️ “phone”: telefone do destinatário no formato ddi ddd numero (somente números)
➡️ “title”: texto do título
➡️ “body”: texto principal
➡️ “footer”: texto do rodapé
➡️ “buttons”:
– type: quick_reply
– text: texto do botão
– id: ID do botão
📌 Opcional repetir até 3 botões
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"openTicket": 0,
"body" : [
{
"phone": "5511956622626",
"title": "Escolha uma opção",
"body": "Clique em uma das opções abaixo:",
"footer": "Teste de Quick Reply",
"buttons": [
{
"type": "quick_reply",
"text": "Sim",
"id": "opcao_sim"
},
{
"type": "quick_reply",
"text": "Não",
"id": "opcao_nao"
},
{
"type": "quick_reply",
"text": "Talvez",
"id": "opcao_talvez"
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

## API Oficial Botão Quick Reply

- URL: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/api-oficial-botao-quick-reply/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Oficial Botão Quick Reply`
- ID: `27438`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/sendInteractive`
- Paths detectados:
  - `/api/messages/sendInteractive`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `buttons`, `document`, `filename`, `footer`, `header`, `id`, `link`, `number`, `reply`, `text`, `title`, `type`

### Resumo / excerpt

🧩 A API de botões Quick Reply permite o envio de mensagens interativas com até 3 botões, estando com a Janela de Atendimento ao Cliente aberta, oferecendo aos a possibilidade de escolher entre opções definidas previamente pelo remetente. A escolha do usuário é enviada como uma mensagem de texto. API: Oficial Verifique aqui os Pré-Requisitos para […]

### Conteúdo integral extraído

🧩 A API de botões Quick Reply permite o envio de mensagens interativas com até 3 botões, estando com a Janela de Atendimento ao Cliente aberta , oferecendo aos a possibilidade de escolher entre opções definidas previamente pelo remetente. A escolha do usuário é enviada como uma mensagem de texto.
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
"type": "button",
"header": {
"type": "document",
"document": {
"link": "https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf",
"filename": "catalogo-produtos-2024.pdf"
}
},
"body": {
"text": "Confira nosso catálogo completo com todos os produtos disponíveis e escolha o que mais combina com você!"
},
"footer": {
"text": "Rodapé opcional"
},
"buttons": [
{
"type": "reply",
"reply": {
"id": "fazer_pedido",
"title": "Fazer Pedido"
}
},
{
"type": "reply",
"reply": {
"id": "falar_vendedor",
"title": "Falar com Vendedor"
}
},
{
"type": "reply",
"reply": {
"id": "cancelar_mensagens",
"title": "Cancelar Mensagens"
}
]
}
➡️ “ number “: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “ type “: button
➡️ “ header ” (opcional): pode ser text
, image
, video
ou document
💬 exemplo texto
“header”: {
“type”: “text”,
“text”: “Meu cabeçalho Opcional”
}
📸 exemplo imagem
“header”: {
“type” : “image” ,
“image” : {
“link” : “https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883”
}
🎵 exemplo áudio
// a Meta não tem suporte a Áudio no cabeçalho
🎥 exemplo vídeo
“header”: {
“type”: “video”,
“video” : {
“link” : “https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4”
}
📄 exemplo documento
“header”: {
“type”: “document”,
“document”: {
“link”: “https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf”,
“filename”: “livro.pdf”
}
➡️ “ body “:
– text : digite sua mensagem (máximo de 1024 caracteres)
➡️ “ footer “:
– text : rodapé opcional
➡️ “ buttons “:
– type : reply
– reply :
–> id : defina um id
–> title : texto do botão (máximo de 20 caracteres)
📌 Opcional repetir até 3 botões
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
"type": "button",
"header": {
"type": "document",
"document": {
"link": "https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf",
"filename": "catalogo-produtos-2024.pdf"
}
},
"body": {
"text": "Confira nosso catálogo completo com todos os produtos disponíveis e escolha o que mais combina com você!"
},
"footer": {
"text": "Rodapé opcional"
},
"buttons": [
{
"type": "reply",
"reply": {
"id": "fazer_pedido",
"title": "Fazer Pedido"
}
},
{
"type": "reply",
"reply": {
"id": "falar_vendedor",
"title": "Falar com Vendedor"
}
},
{
"type": "reply",
"reply": {
"id": "cancelar_mensagens",
"title": "Cancelar Mensagens"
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

## API Botão Ligação

- URL: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/api-botao-ligacao-pro/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão Ligação`
- ID: `22781`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendButtonsPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `buttons`, `footer`, `openTicket`, `phone`, `phoneNumber`, `text`, `title`, `type`

### Resumo / excerpt

🧩 A API de botão Ligação permite o envio de uma mensagem com até 3 botões para que o usuário inicie uma ligação. API: Pro Verifique aqui os Pré-Requisitos para utilizar Botões Endpoint https:///api/messages/whatsmeow/sendButtonsPRO Método POST Autenticação Bearer {seutokenaqui} Payload { “openTicket”: 0, “body” : [ { “phone”: “”, “title”: “Precisa de atendimento?”, “body”: “Clique para ligar!”, […]

### Conteúdo integral extraído

🧩 A API de botão Ligação permite o envio de uma mensagem com até 3 botões para que o usuário inicie uma ligação.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar Botões
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"openTicket": 0,
"body" : [
{
"phone": "5511956622626",
"title": "Precisa de atendimento?",
"body": "Clique para ligar!",
"footer": "Central de Atendimento",
"buttons": [
{
"type": "call",
"text": "Ligar setor Comercial",
"phoneNumber": "+5511988888888"
},
{
"type": "call",
"text": "Ligar setor Financeiro",
"phoneNumber": "+5511977777777"
},
{
"type": "call",
"text": "Ligar setor Expedição",
"phoneNumber": "+5511966666666"
}
]
}
]
}
➡️ “openTicket”:
– “0” Não abre ticket
– “1” Abre Ticket
➡️ “phone”: telefone do destinatário no formato ddi ddd numero (somente números)
➡️ “title”: texto do título
➡️ “body”: texto principal
➡️ “footer”: texto do rodapé
➡️ “buttons”:
– type: call
– text: texto do botão
– phoneNumber: +numero
📌 Opcional repetir até 3 botões.
📌 É possível combinar botões type “call”, “url” e “copy” no mesmo envio.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"openTicket": 0,
"body" : [
{
"phone": "5511956622626",
"title": "Precisa de atendimento?",
"body": "Clique para ligar!",
"footer": "Central de Atendimento",
"buttons": [
{
"type": "call",
"text": "Ligar setor Comercial",
"phoneNumber": "+5511988888888"
},
{
"type": "call",
"text": "Ligar setor Financeiro",
"phoneNumber": "+5511977777777"
},
{
"type": "call",
"text": "Ligar setor Expedição",
"phoneNumber": "+5511966666666"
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

## API Botão Pix

- URL: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/api-botao-pix-pro/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão Pix`
- ID: `22783`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO`
- Paths detectados:
  - `/api/messages/whatsmeow/sendButtonsPRO`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `buttons`, `footer`, `openTicket`, `phone`, `pixKey`, `pixType`, `text`, `title`, `type`

### Resumo / excerpt

🧩 A API de botão Pix permite o envio de uma mensagem para copiar e pagar em seu PIX. API: Pro Verifique aqui os Pré-Requisitos para utilizar Botões Endpoint https:///api/messages/whatsmeow/sendButtonsPRO Método POST Autenticação Bearer {seutokenaqui} Payload { “openTicket”: 0, “body” : [ { “phone”: “”, “title”: “Pagamento com PIX”, “body”: “Clique para pagar com PIX!”, “footer”: […]

### Conteúdo integral extraído

🧩 A API de botão Pix permite o envio de uma mensagem para copiar e pagar em seu PIX.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar Botões
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"openTicket": 0,
"body" : [
{
"phone": "5511956622626",
"title": "Pagamento com PIX",
"body": "Clique para pagar com PIX!",
"footer": "Pedido #123",
"buttons": [
{
"type": "pix",
"text": "Pagar com PIX",
"pixKey": "seu-codigo-pix",
"pixType": "evp"
}
]
}
]
}
➡️ “openTicket”:
– “0” Não abre ticket
– “1” Abre Ticket
➡️ “phone”: telefone do destinatário no formato ddi ddd numero (somente números)
➡️ “title”: texto do título
➡️ “body”: texto principal
➡️ “footer”: texto do rodapé
➡️ “buttons”:
– type: pix
– text: texto ao lado da imagem
– pixKey: texto copiado após o clique
– pixType: tipo da chave, pode ser email, phone, cpf, cnpj ou EVP
📌 Opcional repetir até 3 botões.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"openTicket": 0,
"body" : [
{
"phone": "5511956622626",
"title": "Pagamento com PIX",
"body": "Clique para pagar com PIX!",
"footer": "Pedido #123",
"buttons": [
{
"type": "pix",
"text": "Pagar com PIX",
"pixKey": "seu-codigo-pix",
"pixType": "evp"
}
]
}
]
}',
// "pixType": email, phone, cpf, cnpj ou evp
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
