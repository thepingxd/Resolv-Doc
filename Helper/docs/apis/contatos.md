# APIs — Contatos

Documentos nesta seção: **9**

## Índice

- **Contatos** — Método: `—` — Endpoint/URL: `—`
- **API Criar Contato** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/contacts`
- **API Criar Contato (com validação)** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/contactswv`
- **API Validar Contato** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/isValid`
- **Obter um Contato** — Método: `GET` — Endpoint/URL: `https://api.resolv.chat/api/contacts/single`
- **API Obter Contatos** — Método: `GET` — Endpoint/URL: `https://api.resolv.chat/api/contacts/all`
- **API Obter Contatos por Tag** — Método: `GET` — Endpoint/URL: `https://api.resolv.chat/api/contacts/findbytag`
- **API Atualizar Contato** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/contact/update`
- **API Deletar TODOS os Contatos** — Método: `DELETE` — Endpoint/URL: `https://api.resolv.chat/contacts-delete`

## Contatos

- URL: `https://help.resolv.chat/principal/apis/contatos/`
- Breadcrumb: `Principal > APIs > Contatos`
- ID: `17179`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Resumo / excerpt

I’m sorry, but you haven’t provided any content for me to generate an excerpt from. Could you please provide some information or context for me to work with?

### Conteúdo integral extraído

_Sem conteúdo textual extraído._

## API Criar Contato

- URL: `https://help.resolv.chat/principal/apis/contatos/api-criar-contato/`
- Breadcrumb: `Principal > APIs > Contatos > API Criar Contato`
- ID: `17252`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/contacts`
- Paths detectados:
  - `/api/contacts`
- Auth Bearer citada: `True`
- Campos JSON detectados: `aniversario`, `carteiraId`, `cidade`, `cpfcnpj`, `email`, `endereco`, `estado`, `extraInfo`, `genero`, `name`, `number`, `referencia`, `value`

### Resumo / excerpt

A API Baileys permite a criação de contatos na empresa. Utilize o Endpoint POST com o URL fornecido e envie os dados necessários no formato JSON. Ao cadastrar um novo contato, a API retornará um payload com as informações do contato adicionado.

### Conteúdo integral extraído

🧩 Criar um contato em sua empresa.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/contacts
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"name": "José Silva",
"number": "5511956622626",
"email": "email@email.com",
"cpfcnpj": "000.111.222-33",
"genero": "masculino",
"estado": "SP",
"cidade": "São Paulo",
"referencia": "indicado por Lucas",
"aniversario": "1982-11-20T07:52",
"endereco": "Av Principal 987",
"carteiraId": "",
"extraInfo": [
{
"name": "Tamanho",
"value": "1,80 m"
},
{
"name": "Peso",
"value": "90 kg"
}
]
}
➡️ “dados gerais”: os campos são auto explicativos, de formatação livre
➡️ “referencia”: quem indicou o contato
➡️ “aniversário”: data de nascimento no formato
ANO-MES-DIA(letra T)HORA:MINUTO
Ex: 1982-11-20T07:52
➡️ “carteiraId”: ID do atendente da carteira (caso habilitado)
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/contacts',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"name": "José Silva",
"number": "5511956622626",
"email": "email@email.com",
"cpfcnpj": "000.111.222-33",
"genero": "masculino",
"estado": "SP",
"cidade": "São Paulo",
"referencia": "indicado por Lucas",
"aniversario": "1982-11-20T07:52",
"endereco": "Av Principal 987",
"carteiraId": "",
"extraInfo": [
{
"name": "Tamanho",
"value": "1,80 m"
},
{
"name": "Peso",
"value": "90 kg"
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

## API Criar Contato (com validação)

- URL: `https://help.resolv.chat/principal/apis/contatos/api-criar-contato-com-validacao/`
- Breadcrumb: `Principal > APIs > Contatos > API Criar Contato (com validação)`
- ID: `17254`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/contactswv`
- Paths detectados:
  - `/api/contactswv`
- Auth Bearer citada: `True`
- Campos JSON detectados: `aniversario`, `carteiraId`, `cidade`, `cpfcnpj`, `email`, `endereco`, `estado`, `extraInfo`, `genero`, `name`, `number`, `referencia`, `value`

### Resumo / excerpt

API Baileys: Crie um contato em sua empresa utilizando o endpoint POST fornecido. O exemplo de retorno ao cadastrar um contato inclui informações como nome, número, e-mail, e dados extras. Se o contato já existir, o retorno indicará isso. Em caso de invalidez, o payload de resposta refletirá essa condição.

### Conteúdo integral extraído

🧩 Criar um contato (com validação do número whatsapp) em sua empresa.
API: Básica, Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/contactswv
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"name": "José Silva",
"number": "5511956622626",
"email": "email@email.com",
"cpfcnpj": "000.111.222-33",
"genero": "masculino",
"estado": "SP",
"cidade": "São Paulo",
"referencia": "indicado por Lucas",
"aniversario": "1982-11-20T07:52",
"endereco": "Av Principal 987",
"carteiraId": "",
"extraInfo": [
{
"name": "Tamanho",
"value": "1,80 m"
},
{
"name": "Peso",
"value": "90 kg"
}
]
}
➡️ “dados gerais”: os campos são auto explicativos, de formatação livre
➡️ “referencia”: quem indicou o contato
➡️ “aniversário”: data de nascimento no formato
ANO-MES-DIA(letra T)HORA:MINUTO
Ex: 1982-11-20T07:52
➡️ “carteiraId”: ID do atendente da carteira (caso habilitado)
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/contactswv',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"name": "José Silva",
"number": "5511956622626",
"email": "email@email.com",
"carteiraId": "", // null ou vazio para não utilizar
"extraInfo": [
{
"name": "Código",
"value": "0"
},
{
"name": "Valor do Lead",
"value": "0"
},
{
"name": "CEP",
"value": "0"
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

## API Validar Contato

- URL: `https://help.resolv.chat/principal/apis/contatos/api-validar-contato/`
- Breadcrumb: `Principal > APIs > Contatos > API Validar Contato`
- ID: `17256`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/isValid`
- Paths detectados:
  - `/api/isValid`
- Auth Bearer citada: `True`
- Campos JSON detectados: `number`

### Resumo / excerpt

The BaileysValide API allows you to validate a contact on WhatsApp. Utilize the endpoint POST to check if a contact is valid by sending a request to the specified URL. The API requires HTTPS requests with tools like cURL, including the number to be validated in the request payload. The API response will indicate if the contact is valid or invalid.

### Conteúdo integral extraído

🧩 Valide se um contato é um número válido no whatsapp.
Se for válido, o número retornado vem formatado corretamente em 8 ou 9 .
⚠️ Atenção: a validação de contato funciona apenas se em
Configurações Ignorar Validação de Contatos?
estiver definido como Não. Além disso, em
Conexões
deve ter uma Conexão marcada como Padrão.
API: Básica, Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/isValid
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/isValid',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## Obter um Contato

- URL: `https://help.resolv.chat/principal/apis/contatos/obter-um-contato/`
- Breadcrumb: `Principal > APIs > Contatos > Obter um Contato`
- ID: `24336`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `GET`
- URLs detectadas:
  - `https://api.resolv.chat/api/contacts/single`
- Paths detectados:
  - `/api/contacts/single`
- Auth Bearer citada: `True`
- Campos JSON detectados: `number`

### Resumo / excerpt

🧩 Obter informações de um contato de sua empresa. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/contacts/single Método GET Autenticação Bearer {seutokenaqui} Payload { “number”: “” } ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números). APIUtilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração. […]

### Conteúdo integral extraído

🧩 Obter informações de um contato de sua empresa.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/contacts/single
Método
GET
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/contacts/single',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'GET',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Obter Contatos

- URL: `https://help.resolv.chat/principal/apis/contatos/api-obter-contatos/`
- Breadcrumb: `Principal > APIs > Contatos > API Obter Contatos`
- ID: `17258`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `GET`
- URLs detectadas:
  - `https://api.resolv.chat/api/contacts/all`
- Paths detectados:
  - `/api/contacts/all`
- Auth Bearer citada: `True`

### Resumo / excerpt

Baileys API allows you to retrieve all contacts from your account using the GET endpoint: https://[apidoc_backendurl]/api/contacts/all. Utilize the provided code snippet with tools like cURL to make HTTPS requests, ensuring you include your authorization token in the header for successful integration.

### Conteúdo integral extraído

🧩 Obter todos os contatos de sua empresa.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/contacts/all
Método
GET
Autenticação
Bearer {seutokenaqui}
Payload
// sem payload
➡️ sem payload
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/contacts/all',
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

## API Obter Contatos por Tag

- URL: `https://help.resolv.chat/principal/apis/contatos/api-obter-contatos-por-tag/`
- Breadcrumb: `Principal > APIs > Contatos > API Obter Contatos por Tag`
- ID: `17260`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `GET`
- URLs detectadas:
  - `https://api.resolv.chat/api/contacts/findbytag`
- Paths detectados:
  - `/api/contacts/findbytag`
- Auth Bearer citada: `True`
- Campos JSON detectados: `tagid`

### Resumo / excerpt

The API “Baileys” allows users to retrieve all contacts based on tags marked in their tickets. The endpoint for this functionality is a GET request to “https://[apidoc_backendurl]/api/contacts/findbytag”. Users can utilize the provided code snippet to make HTTPS requests using tools like cURL or integration libraries, ensuring the inclusion of necessary headers such as Content-Type and Authorization with a bearer token.

### Conteúdo integral extraído

🧩 Obter todos os contatos por tags marcadas em seus tickets.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/contacts/findbytag
Método
GET
Autenticação
Bearer {seutokenaqui}
Payload
{
"tagid":"56"
}
➡️ “tagid”: ID da tag
ou array para mais tags ex “tagid”: [56,47]
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/contacts/findbytag',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'GET',
CURLOPT_POSTFIELDS =>'{
"tagid":"56"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Atualizar Contato

- URL: `https://help.resolv.chat/principal/apis/contatos/api-atualizar-contato/`
- Breadcrumb: `Principal > APIs > Contatos > API Atualizar Contato`
- ID: `17262`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/contact/update`
- Paths detectados:
  - `/api/contact/update`
- Auth Bearer citada: `True`
- Campos JSON detectados: `aniversario`, `carteiraId`, `cidade`, `cpfcnpj`, `email`, `endereco`, `estado`, `extraInfo`, `genero`, `id`, `name`, `number`, `referencia`, `value`

### Resumo / excerpt

The API BaileysAtualizar allows users to update a contact within their account. To utilize this API, refer to the provided endpoint and use the specified code in HTTPS requests with tools like cURL or integration libraries. Include necessary parameters such as contact information and authentication token for successful execution.

### Conteúdo integral extraído

🧩 Atualiza um contato de sua empresa através do ID
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/contact/update
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"id": "31",
"name": "José Silva",
"number": "5511956622626",
"email": "email@email.com",
"cpfcnpj": "000.111.222-33",
"genero": "masculino",
"estado": "SP",
"cidade": "São Paulo",
"referencia": "indicado por Lucas",
"aniversario": "1982-11-20T07:52",
"endereco": "Av Principal 987",
"carteiraId": "",
"extraInfo": [
{
"name": "Tamanho",
"value": "1,80 m"
},
{
"name": "Peso",
"value": "90 kg"
}
]
}
➡️ “id”: ID do contato cadastrado na plataforma
➡️ “dados gerais”: os campos são auto explicativos, de formatação livre
➡️ “referencia”: quem indicou o contato
➡️ “aniversário”: data de nascimento no formato
ANO-MES-DIA(letra T)HORA:MINUTO
Ex: 1982-11-20T07:52
➡️ “carteiraId”: ID do atendente da carteira (caso habilitado)
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/contact/update',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"id": "31",
"name": "José Silva",
"number": "5511956622626",
"email": "email@email.com",
"cpfcnpj": "000.111.222-33",
"genero": "masculino",
"estado": "SP",
"cidade": "São Paulo",
"referencia": "indicado por Lucas",
"aniversario": "1982-11-20T07:52",
"endereco": "Av Principal 987",
"carteiraId": "",
"extraInfo": [
{
"name": "Tamanho",
"value": "1,80 m"
},
{
"name": "Peso",
"value": "90 kg"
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

## API Deletar TODOS os Contatos

- URL: `https://help.resolv.chat/principal/apis/contatos/api-deletar-todos-os-contatos/`
- Breadcrumb: `Principal > APIs > Contatos > API Deletar TODOS os Contatos`
- ID: `17264`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `DELETE`
- URLs detectadas:
  - `https://api.resolv.chat/contacts-delete`
- Auth Bearer citada: `False`

### Resumo / excerpt

🧩 Delete TODOS os contatos de sua empresa. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Atenção! Repita quantas vezes forem necessárias para que todos sejam excluídos. Isto pode levar horas dependendo da quantidade de mensagens e tickets. Faça por conta e risco e de preferência fora do horário comercial Endpoint https:///contacts-delete Método DELETE Autenticação […]

### Conteúdo integral extraído

🧩 Delete TODOS os contatos de sua empresa.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Atenção!
Repita quantas vezes forem necessárias para que todos sejam excluídos. Isto pode levar horas dependendo da quantidade de mensagens e tickets.
Faça por conta e risco e de preferência fora do horário comercial
Endpoint
https://api.resolv.chat/contacts-delete
Método
DELETE
Autenticação
Bearer {seutokenaqui}
Payload
// sem payload
➡️ sem payload: repita a chamada da API quantas vezes forem necessárias até apagar todos os contatos.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/contacts-delete',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'DELETE',
CURLOPT_HTTPHEADER => array(
'Authorization: {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
