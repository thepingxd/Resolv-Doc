# APIs — Conexões

Documentos nesta seção: **5**

## Índice

- **Conexões** — Método: `—` — Endpoint/URL: `—`
- **API Criar Conexão** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/nova-conexao`
- **API Obter QR Code** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/whatsappqrcodepro`
- **API Status das Conexões** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/whatsapp-status`
- **API Reiniciar Conexões** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/whatsapp-restart, https://api.resolv.chat/api/whatsapp-restart/`

## Conexões

- URL: `https://help.resolv.chat/principal/apis/conexoes/`
- Breadcrumb: `Principal > APIs > Conexões`
- ID: `17542`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Resumo / excerpt

I’m sorry, but since there was no content provided, I’m unable to generate a concise excerpt. If you have any information or text you’d like me to work with, please feel free to share it with me.

### Conteúdo integral extraído

_Sem conteúdo textual extraído._

## API Criar Conexão

- URL: `https://help.resolv.chat/principal/apis/conexoes/api-criar-conexao/`
- Breadcrumb: `Principal > APIs > Conexões > API Criar Conexão`
- ID: `21288`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/nova-conexao`
- Paths detectados:
  - `/api/nova-conexao`
- Auth Bearer citada: `True`
- Campos JSON detectados: `isDefault`, `name`, `token`, `webhook`

### Resumo / excerpt

I’m sorry, but it seems that there is no content provided for me to generate an excerpt from. If you provide me with some information or a text, I would be happy to help create a concise excerpt for you.

### Conteúdo integral extraído

🧩 Criar um nova conexão em sua empresa.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/nova-conexao
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"name": "principal",
"isDefault": false,
"token": "tokenaleatorio213",
"webhook": null
}
➡️ “name”: nome da conexão.
➡️ “isDefault”: definir se é uma conexão padrão. true
ou false
➡️ “token”: defina um token ou deixe “”
➡️ “webhook”: null
ou defina a url do seu webhook
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/nova-conexao',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"name": "principal",
"isDefault": false,
"token": "tokenaleatorio213",
"webhook": null
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Obter QR Code

- URL: `https://help.resolv.chat/principal/apis/conexoes/api-obter-qr-code/`
- Breadcrumb: `Principal > APIs > Conexões > API Obter QR Code`
- ID: `20371`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/whatsappqrcodepro`
- Paths detectados:
  - `/api/whatsappqrcodepro`
- Auth Bearer citada: `True`
- Campos JSON detectados: `QRCode`, `code`, `data`, `qrcode`, `success`

### Resumo / excerpt

The APIdoZapPro API retrieves the QR CODE for reading requested connections. Utilize the provided endpoint, method, authentication, and payload details for integration. Use tools like cURL or integration libraries to make HTTPS requests. Sample response payload includes the QR Code data in base64 format for successful connections.

### Conteúdo integral extraído

🧩 Obtém o código do QR CODE , para fazer a leitura da conexão solicitada.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/whatsappqrcodepro
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
// sem payload
➡️ sem payload
Modelos
API
Flowbuilder
N8N
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/whatsappqrcodepro',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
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
let endpoint = "https://{{backendURL}}/api/whatsappqrcodepro";
let method = "POST";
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
maxBodyLength: Infinity
});
return response.data;
} catch (error) {
return "Algo deu errado: " + error.message;
}
N8N
Copie o código e cole em qualquer ponto do seu fluxo no N8N para adicionar o nó.
em breve
Retorno de API (Payload de Resposta)
Exemplo de retorno de solicitação do código QR Code:
{
"qrcode": {
"data": {
"code": 200,
"data": {
"QRCode": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAQAAAAEAAQMAAABmvDolAAAABlBMVEX///8AAABVwtN+AAAEz0lEQVR42uyZPW7rvhLFD8GCnbkBQ9qGCwHckkt1ZKfSWxKgwtug4A2MOhYEz8PITm5u7VjF+18WAZL8DMiar3OG+Hf+W8eQTFewDhilGd7JjY/qJiE5HwRk2OTJOlxGaf2MeDOsoTjJsEcBK5d0lf6x3BNPfQ3Jc822RFm5/CIQPWsg5WSqS9FkO2M8GrhKAzCKJ+d4059jxIFAhp1InMPshNneJ57Mo8aCH8H6NEt9up268zCOP5P2PWA/EeujYqTPtoxoOA9j/Kv+PguYPIRJYOrg6D15n9hMHkawOwyAWSquwgfLCOmAEczn50f3WLwPmByYouR+YQK53NN1W1kRZV2XgwBgQCTNYwYEHS7xhp5zTGhdOAgwLSwU3+zCwmY4O+23S4lgswcB6MLsKHwsc6RZZ1euJ1MHDVz3S4BWd7myz3YexefhEnnC2bJ482egfBjQYLgb9T3QCxAmak6ODsxf1fdpwKw1pKvAsjivKRBleybo2obfAQD9m0c/h0lLHe625bMto+/bKyc/D3SBBezO+kRUMQGy2hTRYI8CDKu7CTBcRpo2uCm17hymies64yhgDtNNjPZ58dlq6WkzjGzmlwCTh8ElD1hSYPbeYipG/d+r9D4OwFQ73Xw+hzKywd5TfHZfNLMcBfR1gOf6mC/Rn/rlXvyW7TJROjzr4m1A5SdFzGMOJNdFs24li+Mr7Y8AcphHLz0XTt5zDmlvOjHRvDrM5wGY2SaP9kz7lfcSYR7VEV3/CtYBQIUT36sp8UC4FzBbMvn8pXLeBrqgXQXnsPcWlkjpzrZAAzMfA5iVs0u7XIzYtPzpdaBE0SgdBJDLJKKSYYRR2Szo8zA6WdsvAbt+EFk5h8mrKnapAYGT6NMdA5jnEDF5cEV/uU+3ZjLGkXyZoAMAHRuea9Vs3JqdXeKa4ZLkvuKXgIWTiPaZJGK0wxj1vNil4THAPj2ufn3UC8RzmaOces6IwpeG+Txg1mWZErozLk7NbqC0niop+oaDACDU0VNdUkTrBkdppoYpsetfkvVtoENIUXZNROkrXDJ8zKpIXxLlAGB3PNI/1GmyqXrxDcP4tEcHATpQItoZFwj6RWn13SN7/pk4bwF7u4xex9TEjRXwWt2uYP1yKJ8H1hp4gwZ/xNYGxLTlfo6J30uzjwPAMABiMi7jvlNyt42PpcCva8UxgMlhmdTz6jQzWv7JMyMm+d6BvAugs/MI9KrMPVldgpgKOO3z81EALMV351AcT2oI/KnPQ5x8QzgIMC3UKGqCwuS3Fsrom3ksJX7L5rcBdR7luueX86qHmbyO0iL5Jf4/DxiyjuBzcdJ2uXjCWX3R19T7PKBEiZ45zI6b+k2+XtSXnvw8oKUwesIuakjbECaq99cZn18u6X2g2ik9fbwGYXay5Z7lh476OIC9qUif9x1ptuqIzGNhEfO96vk08LqFaVYLf1sXTcmVyzTJ+tc1zTtAhp1u6KudIVu29+RF5amq4uUoYL8BYbbLc1dXHLk+aiz8WmAeA0yJax0u8Gy4QEsPI2R95eQxQPIesHPUNsjkG+xCov/xLd4DMmyC7+tw0YKubt8kLlP6TrkDgP0WRkUTKSTvqoprYOEfv/lp4N/5/zn/CwAA///F+Iz21r9f2gAAAABJRU5ErkJggg=="
},
"success": true
}

## API Status das Conexões

- URL: `https://help.resolv.chat/principal/apis/conexoes/api-status-das-conexoes/`
- Breadcrumb: `Principal > APIs > Conexões > API Status das Conexões`
- ID: `17544`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/whatsapp-status`
- Paths detectados:
  - `/api/whatsapp-status`
- Auth Bearer citada: `True`
- Campos JSON detectados: `WhatsappQueue`, `battery`, `channel`, `closeMessage`, `color`, `companyId`, `complationMessage`, `coverImage`, `createdAt`, `excluded`, `excludedwpw`, `farewellMessage`, `greetingMessage`, `hubtoken`, `id`, `ignoreNumbers`, `importmessages`, `inatividade`, `inatividadeNQ`, `isDefault`, `ixcrandom`, `markasread`, `name`, `number`, `outOfHoursMessage`, `plugged`, `provider`, `qrcode`, `queueId`, `queues`, `ratingMessage`, `removido`, `retries`, `selectedCommentQueueId`, `selectedInterval`, `selectedMoveQueueId`, `status`, `token`, `updatedAt`, `webhook`, `whatsappId`, `whatsapps`, `whatsmeowid`, `whatsmeowname`, `whatsmeowtoken`, `whatsmeowurl`, `whavoip_token`

### Resumo / excerpt

Baileys API allows you to check the status of all connections within a company using a POST request to the endpoint ‘https://[apidoc_backendurl]/api/whatsapp-status/’. The API returns detailed information about each connection, such as ID, name, status, and other properties related to the company.

### Conteúdo integral extraído

🧩 Verificar status de TODAS as conexões da empresa.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/whatsapp-status
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
// sem payload
➡️ sem payload
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/whatsapp-status',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
Retorno de API (Payload de Resposta)
A API retorna todas as conexões da empresa, da qual a conexão (token) que fez a chamada pertence.
Cada objeto da resposta corresponde a uma empresa e suas propriedades. Veja um exemplo com 2 empresas (id 1 e id 23):
{
"whatsapps": [
{
"id": 1,
"name": "Principal",
"qrcode": "",
"status": "CONNECTED",
"channel": "whatsapp",
"whatsmeowurl": null,
"whatsmeowname": null,
"whatsmeowtoken": null,
"whatsmeowid": null,
"battery": null,
"plugged": null,
"retries": 0,
"greetingMessage": "",
"farewellMessage": "",
"complationMessage": "",
"outOfHoursMessage": "",
"ratingMessage": "",
"closeMessage": "",
"provider": "beta",
"isDefault": true,
"companyId": 1,
"token": "32183831i231u23u321u13u1exemplo",
"hubtoken": null,
"webhook": "https://go.dominio.com.br/webhook",
"ignoreNumbers": "",
"number": "5511999999999",
"selectedInterval": 0,
"selectedMoveQueueId": null,
"selectedCommentQueueId": null,
"excluded": 0,
"excludedwpw": 0,
"ixcrandom": 0,
"markasread": 1,
"importmessages": 0,
"coverImage": null,
"inatividade": 0,
"inatividadeNQ": 0,
"whavoip_token": null,
"removido": false,
"createdAt": "2025-01-20T13:40:06.216Z",
"updatedAt": "2025-02-28T09:00:11.909Z",
"queues": [
{
"id": 1,
"name": "# Inicial",
"color": "#ab149e",
"greetingMessage": "",
"WhatsappQueue": {
"whatsappId": 1,
"queueId": 1,
"createdAt": "2025-02-20T15:03:10.210Z",
"updatedAt": "2025-02-20T15:03:10.210Z"
}
]
},
{
"id": 23,
"name": "Campanha",
"qrcode": "2@GccyPxvlLtJl6bxbraRZCU5r3CHj8MxC68OrTJ+45syDCH9qj8M4TXnD5YiS+CmotIyw3aAYEdnzYqwQUZk3/1h14I=,qoY8xVobj9o7zQlXyRMvIJHTg+SNBTFEqc657dwsnhs=,09wia6geUq8cNenZ9C29lZvTFubDtkGwOsWf8dXeg0Q=,F6zwYrFfBZqwMmvj3Ylb2O1biclBu+jcm/AZ6sFK9Xs=",
"status": "DISCONNECTED",
"channel": "whatsapp",
"whatsmeowurl": null,
"whatsmeowname": null,
"whatsmeowtoken": null,
"whatsmeowid": null,
"battery": null,
"plugged": null,
"retries": 0,
"greetingMessage": "",
"farewellMessage": "",
"complationMessage": "",
"outOfHoursMessage": "",
"ratingMessage": "",
"closeMessage": "",
"provider": "beta",
"isDefault": false,
"companyId": 1,
"token": "zaza",
"hubtoken": null,
"webhook": "",
"ignoreNumbers": "",
"number": "",
"selectedInterval": 0,
"selectedMoveQueueId": null,
"selectedCommentQueueId": null,
"excluded": 0,
"excludedwpw": 0,
"ixcrandom": 0,
"markasread": 0,
"importmessages": 0,
"coverImage": null,
"inatividade": 0,
"inatividadeNQ": 0,
"whavoip_token": "",
"removido": false,
"createdAt": "2025-02-27T13:14:37.942Z",
"updatedAt": "2025-02-28T09:01:52.181Z",
"queues": []
}
]
}

## API Reiniciar Conexões

- URL: `https://help.resolv.chat/principal/apis/conexoes/api-reiniciar-conexoes/`
- Breadcrumb: `Principal > APIs > Conexões > API Reiniciar Conexões`
- ID: `17546`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/whatsapp-restart`
  - `https://api.resolv.chat/api/whatsapp-restart/`
- Paths detectados:
  - `/api/whatsapp-restart`
  - `/api/whatsapp-restart/`
- Auth Bearer citada: `True`

### Resumo / excerpt

The provided documentation outlines the process to reset all company connections using an API endpoint for WhatsApp restart. The API call requires a bearer token for authorization, and upon successful execution, a response payload confirms the restart with a message: “Whatsapp Remote Restart.”

### Conteúdo integral extraído

🧩 Reiniciar TODAS as conexões da empresa.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/whatsapp-restart
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
// sem payload
➡️ sem payload
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/whatsapp-restart/',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
