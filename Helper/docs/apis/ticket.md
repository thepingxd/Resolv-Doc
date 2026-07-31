# APIs — Ticket

Documentos nesta seção: **13**

## Índice

- **Ticket** — Método: `—` — Endpoint/URL: `—`
- **API Criar Ticket** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/tickets/createTicketAPI`
- **API Obter um Ticket** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/tickets/updateAPI`
- **API Obter Tickets** — Método: `GET` — Endpoint/URL: `https://api.resolv.chat/api/tickets/get`
- **API Obter Tickets do Contato** — Método: `GET` — Endpoint/URL: `https://api.resolv.chat/api/contacts/alltickets`
- **API Obter Protocolos de um Ticket** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/tickets/getproto`
- **API Atualizar Ticket** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/tickets/updateAPI`
- **API Atualizar Tags** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/tags/add`
- **API Encerrar Ticket** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/finish`
- **API Encerrar Ticket em Massa** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/tickets/closestatus`
- **API Encerrar Tickets por "Dias de Inatividade"** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/tickets/closeforced, https://api.resolv.chat/api/tickets/closeforcedAll`
- **API Transferir Tickets para uma Fila** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/tickets/changequeue`
- **API Transferir Tickets entre Conexões** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/tickets/changeconnection`

## Ticket

- URL: `https://help.resolv.chat/principal/apis/ticket/`
- Breadcrumb: `Principal > APIs > Ticket`
- ID: `17177`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Resumo / excerpt

I’m happy to help! Could you please provide the content from which you would like me to generate a concise excerpt?

### Conteúdo integral extraído

_Sem conteúdo textual extraído._

## API Criar Ticket

- URL: `https://help.resolv.chat/principal/apis/ticket/api-criar-ticket/`
- Breadcrumb: `Principal > APIs > Ticket > API Criar Ticket`
- ID: `17236`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/tickets/createTicketAPI`
- Paths detectados:
  - `/api/tickets/createTicketAPI`
- Auth Bearer citada: `True`
- Campos JSON detectados: `contactId`

### Resumo / excerpt

To start a conversation with a client, create a ticket using the API endpoint POST: https://[apidoc_backendurl]/api/tickets/createTicketAPI. Use the provided code snippet with HTTPS requests, such as cURL, ensuring to include the necessary parameters like “contactId” and authorization token for successful integration.

### Conteúdo integral extraído

🧩 Crie um ticket, para iniciar uma conversa com um cliente.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/tickets/createTicketAPI
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"contactId": 9580
}
➡️ “contatctId”: ID do contato cadastrado na plataforma.
– se o contato não tiver um ticket nessa conexão, abre um ticket sem fila no aguardando.
– se o contato já tiver um ticket nessa conexão, nada acontece.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/tickets/createTicketAPI',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"contactId": 9580
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Obter um Ticket

- URL: `https://help.resolv.chat/principal/apis/ticket/api-obter-um-ticket/`
- Breadcrumb: `Principal > APIs > Ticket > API Obter um Ticket`
- ID: `17442`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/tickets/updateAPI`
- Paths detectados:
  - `/api/tickets/updateAPI`
- Auth Bearer citada: `True`
- Campos JSON detectados: `ticketId`

### Resumo / excerpt

To obtain a specific ticket, use the API endpoint `POST` at `https://[apidoc_backendurl]/api/tickets/updateAPI`. Utilize the provided code snippet for HTTPS requests using tools like cURL, ensuring the correct ticket ID is included in the request body along with necessary headers like ‘Content-Type’ and ‘Authorization.’

### Conteúdo integral extraído

🧩 Obter um ticket específico.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/tickets/updateAPI
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"ticketId": "2003"
}
➡️ “ticketId”: ID do Ticket.
– o ticketId é o número que fica entre parênteses em uma conversa.
Por exemplo:
João da Silva (52) | #25678
– nessa situação o ticketId é o 52
– o numero 25678 seria o protocolo (não deve ser usado nessa api)
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/tickets/updateAPI',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"ticketId": "2003" // Informe o ID do Ticket
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Obter Tickets

- URL: `https://help.resolv.chat/principal/apis/ticket/api-obter-tickets/`
- Breadcrumb: `Principal > APIs > Ticket > API Obter Tickets`
- ID: `23742`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `GET`
- URLs detectadas:
  - `https://api.resolv.chat/api/tickets/get`
- Paths detectados:
  - `/api/tickets/get`
- Auth Bearer citada: `True`
- Campos JSON detectados: `date`, `hasMore`, `pageNumber`, `queueIds`, `searchParam`, `status`, `tags`, `updatedAt`, `userId`

### Resumo / excerpt

🧩 Obter tickets via filtro. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/tickets/get Método GET Autenticação Bearer {seutokenaqui} Payload { “pageNumber”: 1, “status”: “open”, “userId”: [1,4], “queueIds”: [3,16], “tags”: [211,216], “date”: null, “updatedAt”: null, “searchParam”: null } ➡️ “pageNumber”: número da página (cada página exibe uma média de 30-40 resultados). O payload […]

### Conteúdo integral extraído

🧩 Obter tickets via filtro.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/tickets/get
Método
GET
Autenticação
Bearer {seutokenaqui}
Payload
{
"pageNumber": 1,
"status": "open",
"userId": [1,4],
"queueIds": [3,16],
"tags": [211,216],
"date": null,
"updatedAt": null,
"searchParam": null
}
➡️ “pageNumber”: número da página (cada página exibe uma média de 30-40 resultados). O payload de resposta "hasMore": true
sinaliza a existência de mais páginas a frente da atual.
➡️ “status”: filtra pelo Status do Ticket.
Se open
–> definir o(s) “userId”
–> definir a(s) “queueIds”
–> opcional “tags”
Se pending
–> “userId” null
–> definir a(s) “queueIds”
–> opcional “tags”
Se closed
os campos não serão filtrados.
–> “userId” null
–> “queueIds” null
–> “tags” null
➡️ “userId”: ID do atendente.
– null
se o status definido for pending
ou closed
– ou IDs dos user em array: [1,4]
se status open
➡️ “queueIds”: ID das Filas.
– null
para filtrar somente SEM FILA
– ou IDs das filas em array: [3,16]
filtra as filas desse ID e também SEM FILAS.
➡️ “tags”: ID das tags
– null
para não filtrar por tags (ou seja, todas)
– ou IDs das tags em array: [211,216]
➡️ “date”: data de criação do ticket.
null
ou no formato ANO-MES-DIA 2025-11-20
➡️ “updatedAt”: data de atualização do ticket.
null
ou no formato ANO-MES-DIA 2027-10-16
➡️ “searchParam”: deixar null
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/tickets/get',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'GET',
CURLOPT_POSTFIELDS =>'{
"pageNumber": 1,
"status": "open",
"userId": [1,4],
"queueIds": [3,16],
"tags": [211,216],
"date": null,
"updatedAt": null,
"searchParam": null
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Obter Tickets do Contato

- URL: `https://help.resolv.chat/principal/apis/ticket/api-obter-tickets-do-contato/`
- Breadcrumb: `Principal > APIs > Ticket > API Obter Tickets do Contato`
- ID: `17238`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `GET`
- URLs detectadas:
  - `https://api.resolv.chat/api/contacts/alltickets`
- Paths detectados:
  - `/api/contacts/alltickets`
- Auth Bearer citada: `True`
- Campos JSON detectados: `number`

### Resumo / excerpt

The API endpoint “https://[apidoc_backendurl]/api/contacts/alltickets” allows you to retrieve all tickets associated with a contact across all connections. Use the provided code snippet for HTTPS requests using tools like cURL. Remember to check the prerequisites for API usage before implementing this functionality.

### Conteúdo integral extraído

🧩 Obter TODOS os tickets do contato, em todas conexões. Lembre-se: um ticket é uma conversa aberta entre um contato e uma conexão.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/contacts/alltickets
Método
GET
Autenticação
Bearer {seutokenaqui}
Payload
{
"number":"5511956622626"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
– atenção: o número precisa ter a mesma quantidade de dígito que está cadastrado na plataforma.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/contacts/alltickets',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'GET',
CURLOPT_POSTFIELDS =>'{
"number":"5511956622626"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Obter Protocolos de um Ticket

- URL: `https://help.resolv.chat/principal/apis/ticket/api-obter-protocolos-de-um-ticket/`
- Breadcrumb: `Principal > APIs > Ticket > API Obter Protocolos de um Ticket`
- ID: `24860`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/tickets/getproto`
- Paths detectados:
  - `/api/tickets/getproto`
- Auth Bearer citada: `True`
- Campos JSON detectados: `ticketId`

### Resumo / excerpt

🧩 Obter os protocolos de um ticket. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/tickets/getproto Método POST Autenticação Bearer {seutokenaqui} Payload { “ticketId”: “2003” } ➡️ “ticketId”: ID do Ticket. – o ticketId é o número que fica entre parênteses em uma conversa. Por exemplo: João da Silva (52) | #25678 […]

### Conteúdo integral extraído

🧩 Obter os protocolos de um ticket .
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/tickets/getproto
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"ticketId": "2003"
}
➡️ “ticketId”: ID do Ticket.
– o ticketId é o número que fica entre parênteses em uma conversa.
Por exemplo:
João da Silva (52) | #25678
– nessa situação o ticketId é o 52
– o numero 25678 seria o protocolo (não deve ser usado nessa api)
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/tickets/getproto',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"ticketId": "2003" // Informe o ID do Ticket
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Atualizar Ticket

- URL: `https://help.resolv.chat/principal/apis/ticket/api-atualizar-ticket/`
- Breadcrumb: `Principal > APIs > Ticket > API Atualizar Ticket`
- ID: `17240`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/tickets/updateAPI`
- Paths detectados:
  - `/api/tickets/updateAPI`
- Auth Bearer citada: `True`
- Campos JSON detectados: `customA`, `customB`, `queueId`, `status`, `ticketId`, `typebot_sessionId`, `userId`

### Resumo / excerpt

The API allows for updating a ticket by modifying its status, queue, agent, typebot, or custom fields. Utilize the endpoint through a POST request to modify specific ticket details using tools like cURL or integration libraries. Provide necessary parameters like ticket ID, status, user ID, queue ID, and custom fields for the update.

### Conteúdo integral extraído

🧩 Atualize um ticket, alterando seu status, fila, atendente ou campos personalizados.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/tickets/updateAPI
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"ticketId": "1067",
"status": "pending",
"userId": "13",
"queueId": "34",
"typebot_sessionId": "CAMPO LIVRE LETRAS E NÚMEROS",
"customA": "CAMPO LIVRE LETRAS E NÚMEROS",
"customB": "CAMPO LIVRE LETRAS E NÚMEROS"
}
➡️ “ticketId”: ID do Ticket.
– o ticketId é o número que fica entre parênteses em uma conversa.
Por exemplo:
João da Silva (52) | #25678
– nessa situação o ticketId é o 52
– o numero 25678 seria o protocolo (não deve ser usado nessa api)
➡️ “status”: open
, pending
, closed
➡️ “userId”: ID do atendente ou null
➡️ “queueId”: ID da fila ou null
➡️ “typebot_sessionId”: ID do typebot.
➡️ “customA”: Informação Livre A.
➡️ “customB”: Informação Livre B.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/tickets/updateAPI',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"ticketId": "1067",
"status": "pending",
"userId": "13",
"queueId": "34",
"typebot_sessionId": "",
"customA": "",
"customB": ""
}',
// Status: open, closed, pending
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Atualizar Tags

- URL: `https://help.resolv.chat/principal/apis/ticket/api-atualizar-tags/`
- Breadcrumb: `Principal > APIs > Ticket > API Atualizar Tags`
- ID: `17250`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/tags/add`
- Paths detectados:
  - `/api/tags/add`
- Auth Bearer citada: `True`
- Campos JSON detectados: `id`, `tags`, `ticketId`

### Resumo / excerpt

The API “TodasVincule tags à um ticket” allows for the linking of tags to a ticket, with all existing tags being removed and replaced by the tags specified in the code. Use the endpoint POST at “https://[apidoc_backendurl]/api/tags/add” and include the ticket ID and tag IDs in the POST request body.

### Conteúdo integral extraído

🧩 Vincule tags à um ticket. Tenha em mente que ao utilizar esse api, todas as tags serão apagadas e serão adicionadas as tags definidas no código.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/tags/add
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"ticketId": 383,
"tags": [
{
"id": 100
},
{
"id": 98
}
]
}
➡️ “ticketId”: ID do Ticket.
– o ticketId é o número que fica entre parênteses em uma conversa.
Por exemplo:
João da Silva (52) | #25678
– nessa situação o ticketId é o 52
– o numero 25678 seria o protocolo (não deve ser usado nessa api)
➡️ “tags.id”: ID da Tag a ser adicionada ao ticket.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/tags/add',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"ticketId": 383,
"tags": [
{
"id": 100
},
{
"id": 98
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

## API Encerrar Ticket

- URL: `https://help.resolv.chat/principal/apis/ticket/api-encerrar-ticket/`
- Breadcrumb: `Principal > APIs > Ticket > API Encerrar Ticket`
- ID: `18915`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/finish`
- Paths detectados:
  - `/api/messages/finish`
- Auth Bearer citada: `True`
- Campos JSON detectados: `ticketId`

### Resumo / excerpt

To close a ticket and change its status, utilize the POST endpoint at ‘https://[apidoc_backendurl]/api/tickets/updateAPI’. Use HTTPS requests with tools like cURL, including JSON data with the ticket ID and status as parameters. Include necessary headers like Content-Type and Authorization with your token for authentication.

### Conteúdo integral extraído

🧩 Encerrar um ticket, alterando seu status.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/finish
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"ticketId": "1067"
}
➡️ “ticketId”: ID do Ticket.
– o ticketId é o número que fica entre parênteses em uma conversa.
Por exemplo:
João da Silva (52) | #25678
– nessa situação o ticketId é o 52
– o numero 25678 seria o protocolo (não deve ser usado nessa api}
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/finish',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"ticketId": "1067"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Encerrar Ticket em Massa

- URL: `https://help.resolv.chat/principal/apis/ticket/api-encerrar-ticket-em-massa/`
- Breadcrumb: `Principal > APIs > Ticket > API Encerrar Ticket em Massa`
- ID: `21796`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/tickets/closestatus`
- Paths detectados:
  - `/api/tickets/closestatus`
- Auth Bearer citada: `True`
- Campos JSON detectados: `all`, `queueId`, `status`

### Resumo / excerpt

🧩 Encerrar um grupo de ticket, a partir do seus status e filas. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/tickets/closestatus Método POST Autenticação Bearer {seutokenaqui} Payload { “status”: “open”, “all”: false, “queueId”: null } ➡️ “status”: status dos tickets a serem fechados.As opções são: open, pending, both ➡️ “all”: define quais conexões […]

### Conteúdo integral extraído

🧩 Encerrar um grupo de ticket, a partir do seus status e filas.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/tickets/closestatus
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"status": "open",
"all": false,
"queueId": null
}
➡️ “status”: status dos tickets a serem fechados.
As opções são: open
, pending
, both
➡️ “all”: define quais conexões terão os tickets filtrados encerrados.
– false
: somente a conexão do token
– true
: todas as conexões
➡️ “queueId”: ID da fila a ser encerrada. Deixe null
se quiser encerrar todas as filas.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/tickets/closestatus',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"status": "open",
"all": false,
"queueId": null
}',
// "status": use open, pending ou both
// "all": true qualquer conexão. Se false, obedece conexão do token
// "queueId": ID da fila
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Encerrar Tickets por "Dias de Inatividade"

- URL: `https://help.resolv.chat/principal/apis/ticket/api-encerrar-tickets-por-dias-de-inatividade/`
- Breadcrumb: `Principal > APIs > Ticket > API Encerrar Tickets por "Dias de Inatividade"`
- ID: `20410`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/tickets/closeforced`
  - `https://api.resolv.chat/api/tickets/closeforcedAll`
- Paths detectados:
  - `/api/tickets/closeforced`
  - `/api/tickets/closeforcedAll`
- Auth Bearer citada: `True`
- Campos JSON detectados: `days`

### Resumo / excerpt

Close all tickets without activity for a specified number of days by changing their status using the API endpoint POST: https://[apidoc_backendurl]/api/tickets/closeforced. Utilize the provided code snippet for HTTPS requests with tools like cURL or integration libraries, ensuring to include the necessary headers and authorization token.

### Conteúdo integral extraído

🧩 Encerrar todos os tickets sem atividade por x dias, alterando seus status.
Temos dois endpoints:
– um para encerrar tickets da conexão atual ,
– outro para encerrar tickets de todas conexões da empresa.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint A - Encerra os tickets apenas da conexão atual
https://api.resolv.chat/api/tickets/closeforced
Endpoint B - Encerra os tickets de todas as conexões da empresa
https://api.resolv.chat/api/tickets/closeforcedAll
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"days":10
}
➡️ “days”: quantidade de dias sem atividade
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/tickets/closeforced',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"days":10
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Transferir Tickets para uma Fila

- URL: `https://help.resolv.chat/principal/apis/ticket/api-transferir-tickets-para-uma-fila/`
- Breadcrumb: `Principal > APIs > Ticket > API Transferir Tickets para uma Fila`
- ID: `19491`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/tickets/changequeue`
- Paths detectados:
  - `/api/tickets/changequeue`
- Auth Bearer citada: `True`
- Campos JSON detectados: `NEW_queueId`

### Resumo / excerpt

This API allows transferring all open tickets to a specific queue by using a POST request to the endpoint provided. The code snippet demonstrates how to make the request using cURL or integration libraries. The response payload example includes details such as total tickets, migrated, skipped, failed, and any errors encountered during the transfer process.

### Conteúdo integral extraído

🧩 Transferir todos os Tickets EM ATENDIMENTO para uma fila específica.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/tickets/changequeue
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"NEW_queueId":94
}
➡️ “NEW_queueId”: ID da fila a ser transferidos os tickets abertos.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/tickets/changequeue',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"NEW_queueId":94
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Transferir Tickets entre Conexões

- URL: `https://help.resolv.chat/principal/apis/ticket/api-transferir-tickets-entre-conexoes/`
- Breadcrumb: `Principal > APIs > Ticket > API Transferir Tickets entre Conexões`
- ID: `19499`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/tickets/changeconnection`
- Paths detectados:
  - `/api/tickets/changeconnection`
- Auth Bearer citada: `True`
- Campos JSON detectados: `NEW_connectionId`, `OLD_connectionId`, `errors`, `failed`, `migrated`, `skipped`, `total`

### Resumo / excerpt

This API allows transferring all tickets from one connection to another by specifying the IDs of the old and new connections. The endpoint for this POST request is https://[apidoc_backendurl]/api/tickets/changeconnection. The example payload for the request includes the OLD_connectionId and NEW_connectionId. The response payload includes the total number of tickets transferred, migrated, skipped, failed, and any errors encountered.

### Conteúdo integral extraído

🧩 Transferir todos os Tickets de uma conexão para outra .
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint POST
https://api.resolv.chat/api/tickets/changeconnection
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"OLD_connectionId":158,
"NEW_connectionId":159
}
➡️ “OLD_connectionId”: ID da conexão que irá transferir seus tickets
➡️ “NEW_connectionId”: ID da conexão que recebe a transferência dos tickets
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/tickets/changeconnection',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"OLD_connectionId":158,
"NEW_connectionId":159
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
Retorno de API (Payload de Resposta)
Exemplo de retorno de transferência de tickets entre conexões:
{
"total": 1,
"migrated": 0,
"skipped": 1,
"failed": 0,
"errors": []
}
