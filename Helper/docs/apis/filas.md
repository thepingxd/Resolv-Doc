# APIs — Filas

Documentos nesta seção: **2**

## Índice

- **Filas** — Método: `—` — Endpoint/URL: `—`
- **API Obter Filas da Empresa** — Método: `GET` — Endpoint/URL: `https://api.resolv.chat/api/company/queues`

## Filas

- URL: `https://help.resolv.chat/principal/apis/filas/`
- Breadcrumb: `Principal > APIs > Filas`
- ID: `23908`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Conteúdo integral extraído

_Sem conteúdo textual extraído._

## API Obter Filas da Empresa

- URL: `https://help.resolv.chat/principal/apis/filas/api-obter-filas-da-empresa/`
- Breadcrumb: `Principal > APIs > Filas > API Obter Filas da Empresa`
- ID: `23910`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `GET`
- URLs detectadas:
  - `https://api.resolv.chat/api/company/queues`
- Paths detectados:
  - `/api/company/queues`
- Auth Bearer citada: `True`

### Resumo / excerpt

🧩 Obter todas as Filas de uma Empresa. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/company/queues Método GET Autenticação Bearer {seutokenaqui} Payload // sem payload ➡️ sem payload APIUtilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração. ‘https:///api/company/queues’, CURLOPT_RETURNTRANSFER => true, CURLOPT_ENCODING => ”, CURLOPT_MAXREDIRS => 10, […]

### Conteúdo integral extraído

🧩 Obter todas as Filas de uma Empresa .
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/company/queues
Método
GET
Autenticação
Bearer {seutokenaqui}
Payload
// sem payload
➡️ sem payload
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/company/queues',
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
