# APIs — Equipe

Documentos nesta seção: **3**

## Índice

- **Equipe** — Método: `—` — Endpoint/URL: `—`
- **API Obter Usuários da Empresa** — Método: `GET` — Endpoint/URL: `https://api.resolv.chat/api/company/users`
- **API Transferir Carteira de Clientes** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/contacts/changecarteira`

## Equipe

- URL: `https://help.resolv.chat/principal/apis/equipe/`
- Breadcrumb: `Principal > APIs > Equipe`
- ID: `19494`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Resumo / excerpt

I’m here to help! Just let me know what content you’d like me to summarize for you.

### Conteúdo integral extraído

_Sem conteúdo textual extraído._

## API Obter Usuários da Empresa

- URL: `https://help.resolv.chat/principal/apis/equipe/api-obter-usuarios-da-empresa/`
- Breadcrumb: `Principal > APIs > Equipe > API Obter Usuários da Empresa`
- ID: `23916`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `GET`
- URLs detectadas:
  - `https://api.resolv.chat/api/company/users`
- Paths detectados:
  - `/api/company/users`
- Auth Bearer citada: `True`

### Resumo / excerpt

🧩 Obter todas os Usuários de uma Empresa. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/company/users Método GET Autenticação Bearer {seutokenaqui} Payload // sem payload ➡️ sem payload APIUtilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração. ‘https:///api/company/users’, CURLOPT_RETURNTRANSFER => true, CURLOPT_ENCODING => ”, CURLOPT_MAXREDIRS => 10, […]

### Conteúdo integral extraído

🧩 Obter todas os Usuários de uma Empresa .
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/company/users
Método
GET
Autenticação
Bearer {seutokenaqui}
Payload
// sem payload
➡️ sem payload
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/company/users',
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

## API Transferir Carteira de Clientes

- URL: `https://help.resolv.chat/principal/apis/equipe/api-transferir-carteira-de-clientes/`
- Breadcrumb: `Principal > APIs > Equipe > API Transferir Carteira de Clientes`
- ID: `19496`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/contacts/changecarteira`
- Paths detectados:
  - `/api/contacts/changecarteira`
- Auth Bearer citada: `True`
- Campos JSON detectados: `NEW_carteiraId`, `OLD_carteiraId`

### Resumo / excerpt

This API allows transferring a client portfolio from one team member to another. Utilize the provided endpoint with the “OLD_carteiraId” and “NEW_carteiraId” parameters in a POST request. The response payload includes details like total transfers, successful migrations, skipped transfers, failures, and any potential errors.

### Conteúdo integral extraído

🧩 Transferir toda Carteira de Clientes de um membro da equipe para outro.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/contacts/changecarteira
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"OLD_carteiraId":39,
"NEW_carteiraId":40
}
➡️ “OLD_carteiraId”: ID do User da Equipe que irá transferir sua carteira.
➡️ “NEW_carteiraId”: ID do User da Equipe que recebe a transferência da carteira.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/contacts/changecarteira',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"OLD_carteiraId":39,
"NEW_carteiraId":40
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
