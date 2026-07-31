# APIs — Tarefas

Documentos nesta seção: **5**

## Índice

- **Tarefas** — Método: `—` — Endpoint/URL: `—`
- **API Criar Tarefa** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/tasks/create`
- **API Obter uma Tarefa** — Método: `—` — Endpoint/URL: `—`
- **API Obter Tarefas** — Método: `GET` — Endpoint/URL: `https://api.resolv.chat/api/tasks/list?status=&priority=medium&userId=`
- **API Finalizar Tarefa** — Método: `—` — Endpoint/URL: `—`

## Tarefas

- URL: `https://help.resolv.chat/principal/apis/tarefas/`
- Breadcrumb: `Principal > APIs > Tarefas`
- ID: `25793`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Conteúdo integral extraído

_Sem conteúdo textual extraído._

## API Criar Tarefa

- URL: `https://help.resolv.chat/principal/apis/tarefas/api-criar-tarefa/`
- Breadcrumb: `Principal > APIs > Tarefas > API Criar Tarefa`
- ID: `25801`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/tasks/create`
- Paths detectados:
  - `/api/tasks/create`
- Auth Bearer citada: `True`
- Campos JSON detectados: `assignedTo`, `createdBy`, `description`, `dueDate`, `priority`, `title`

### Resumo / excerpt

🧩 Criar uma tarefa dentro da empresa. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/tasks/create Método POST Autenticação Bearer {seutokenaqui} Payload { “createdBy”: 1, “title”: “Nova tarefa via API”, “description”: “Descrição da tarefa”, “priority”: “high”, “assignedTo”: 4, “dueDate”: “2028-12-30T23:59:59.000Z” } ➡️ “createdBy“: ID do atendente criador dessa tarefa. (*) ➡️ “title”: […]

### Conteúdo integral extraído

🧩 Criar uma tarefa dentro da empresa.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/tasks/create
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"createdBy": 1,
"title": "Nova tarefa via API",
"description": "Descrição da tarefa",
"priority": "high",
"assignedTo": 4,
"dueDate": "2028-12-30T23:59:59.000Z"
}
➡️ “ createdBy “: ID do atendente criador dessa tarefa. (*)
➡️ “ title ”: Título da Tarefa. (*)
➡️ “ description ”: Descrição da Tarefa.
➡️ “ priority ”: high, medium, low (padrão: medium).
➡️ “ assignedTo ”: ID do atendente a quem foi designada essa tarefa.
➡️ “ dueDate ”: Data de vencimento
(formato ISO 8601: YYYY-MM-DDTHH:mm:ss.sssZ
).
(*) = obrigatório
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/tasks/create',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"createdBy": 1,
"title": "Nova tarefa via API",
"description": "Descrição da tarefa",
"priority": "high",
"assignedTo": 4,
"dueDate": "2028-12-30T23:59:59.000Z"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Obter uma Tarefa

- URL: `https://help.resolv.chat/principal/apis/tarefas/api-obter-uma-tarefa/`
- Breadcrumb: `Principal > APIs > Tarefas > API Obter uma Tarefa`
- ID: `25803`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Conteúdo integral extraído

_Sem conteúdo textual extraído._

## API Obter Tarefas

- URL: `https://help.resolv.chat/principal/apis/tarefas/api-obter-tarefas/`
- Breadcrumb: `Principal > APIs > Tarefas > API Obter Tarefas`
- ID: `25805`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `GET`
- URLs detectadas:
  - `https://api.resolv.chat/api/tasks/list?status=&priority=medium&userId=`
- Paths detectados:
  - `/api/tasks/list?status=&priority=medium&userId=`
- Auth Bearer citada: `True`

### Resumo / excerpt

🧩 Criar uma tarefa dentro da empresa. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/tasks/list?status=&priority=medium&userId= Método GET Autenticação Bearer {seutokenaqui} Payload // sem payload, mas com query na URL ➡️ sem payload, use query params na URL (ex: ?status=pending&priority=medium) Lista de Query: ➡️ status: pending ,completed ➡️ priority: high […]

### Conteúdo integral extraído

🧩 Criar uma tarefa dentro da empresa.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/tasks/list?status=&priority=medium&userId=
Método
GET
Autenticação
Bearer {seutokenaqui}
Payload
// sem payload, mas com query na URL
➡️ sem payload, use query params na URL
(ex: ?status=pending&priority=medium
)
Lista de Query:
➡️ status : pending
, completed
➡️ priority : high
, medium
, low
➡️ userId : ID do usuário (encontra o criador, o designado, e o compartilhado com)
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/tasks/list?status=&priority=medium&userId=',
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

## API Finalizar Tarefa

- URL: `https://help.resolv.chat/principal/apis/tarefas/api-finalizar-tarefa/`
- Breadcrumb: `Principal > APIs > Tarefas > API Finalizar Tarefa`
- ID: `25807`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Conteúdo integral extraído

_Sem conteúdo textual extraído._
