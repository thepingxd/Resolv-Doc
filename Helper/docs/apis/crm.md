# APIs — CRM

Documentos nesta seção: **9**

## Índice

- **CRM** — Método: `—` — Endpoint/URL: `—`
- **API Criar Oportunidade** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/oportunidade`
- **API Atualizar Oportunidade** — Método: `PUT` — Endpoint/URL: `https://api.resolv.chat/api/oportunidade`
- **API Deletar Oportunidade** — Método: `DELETE` — Endpoint/URL: `https://api.resolv.chat/api/oportunidade`
- **API Criar Produto** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/products/`
- **API Obter Produtos** — Método: `GET` — Endpoint/URL: `https://api.resolv.chat/products/list`
- **API Obter Produto por ID** — Método: `GET` — Endpoint/URL: `https://api.resolv.chat/products/details`
- **API Atualizar Produto** — Método: `PUT` — Endpoint/URL: `https://api.resolv.chat/api/products`
- **API Deletar Produto** — Método: `DELETE` — Endpoint/URL: `https://api.resolv.chat/api/products`

## CRM

- URL: `https://help.resolv.chat/principal/apis/crm/`
- Breadcrumb: `Principal > APIs > CRM`
- ID: `29450`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Conteúdo integral extraído

_Sem conteúdo textual extraído._

## API Criar Oportunidade

- URL: `https://help.resolv.chat/principal/apis/crm/api-criar-oportunidade/`
- Breadcrumb: `Principal > APIs > CRM > API Criar Oportunidade`
- ID: `29452`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/oportunidade`
- Paths detectados:
  - `/api/oportunidade`
- Auth Bearer citada: `True`
- Campos JSON detectados: `contactId`, `etapadofunil`, `free1`, `free2`, `free3`, `free4`, `message`, `name`, `produto`, `tagIds`, `ticketId`, `userId`, `valor`

### Resumo / excerpt

🧩 Criar uma oportunidade em um ticket. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/oportunidade Método POST Autenticação Bearer {seutokenaqui} Payload { “contactId”: 123, “ticketId”: 456, “userId”: 1, “name”: “Interesse VIP”, “message”: “Cliente interessado no plano VIP”, “etapadofunil”: “Negociação”, “produto”: “Plano Premium”, “valor”: “2500.00”, “free1”: “Indicacao do site”, “free2”: “Contato via whatsapp”, […]

### Conteúdo integral extraído

🧩 Criar uma oportunidade em um ticket.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/oportunidade
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"contactId": 123,
"ticketId": 456,
"userId": 1,
"name": "Interesse VIP",
"message": "Cliente interessado no plano VIP",
"etapadofunil": "Negociação",
"produto": "Plano Premium",
"valor": "2500.00",
"free1": "Indicacao do site",
"free2": "Contato via whatsapp",
"free3": "Bot Inicial",
"free4": "Vendedor Humano",
"tagIds": [1, 3, 5]
}
➡️ “contactId”: ID do contato na plataforma.
“ticketId”: ID do Ticket.
– o ticketId é o número que fica entre parênteses em uma conversa.
Por exemplo:
João da Silva (52) | #25678
– nessa situação o ticketId é o 52
– o numero 25678 seria o protocolo (não deve ser usado nessa api).
➡️ “userId”: ID do atendente.
➡️ “name”: Nome da Oportunidade.
➡️ “message”: Informações adicionais sobre a oportunidade.
➡️ “etapadofunil”: Nome da Etapa do Funil.
➡️ “produto”: Nome do Produto.
➡️ “valor”: Valor no formato decimal (onde os centavos são representados após o “ponto”).
➡️ “free1”: Informações do Campo Livre 1.
➡️ “free2”: Informações do Campo Livre 2.
➡️ “free3”: Informações do Campo Livre 3.
➡️ “free4”: Informações do Campo Livre 4.
➡️ “tagsIds”: Array de ID de tags de CRM.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/oportunidade',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"contactId": 123,
"ticketId": 456,
"userId": 1,
"name": "Interesse VIP",
"message": "Cliente interessado no plano VIP",
"etapadofunil": "Negociação",
"produto": "Plano Premium",
"valor": "2500.00",
"free1": "Indicacao do site",
"free2": "Contato via whatsapp",
"free3": "Bot Inicial",
"free4": "Vendedor Humano",
"tagIds": [1, 3, 5]
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Atualizar Oportunidade

- URL: `https://help.resolv.chat/principal/apis/crm/api-atualizar-oportunidade/`
- Breadcrumb: `Principal > APIs > CRM > API Atualizar Oportunidade`
- ID: `29463`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `PUT`
- URLs detectadas:
  - `https://api.resolv.chat/api/oportunidade`
- Paths detectados:
  - `/api/oportunidade`
- Auth Bearer citada: `True`
- Campos JSON detectados: `etapadofunil`, `free1`, `free2`, `free3`, `free4`, `id`, `message`, `name`, `produto`, `tagIds`, `valor`

### Resumo / excerpt

🧩 Atualizar uma oportunidade em um ticket. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/oportunidade Método PUT Autenticação Bearer {seutokenaqui} Payload { “id”: 148, “name”: “Proposta ao Interessado”, “message”: “Enviamos a Proposta em PDF”, “etapadofunil”: “Proposta Enviada”, “produto”: “Plano Pro”, “valor”: “3000.00”, “free1”: “Adcional 1”, “free2”: “Adcional 2”, “free3”: “Adcional 3”, “free4”: […]

### Conteúdo integral extraído

🧩 Atualizar uma oportunidade em um ticket.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/oportunidade
Método
PUT
Autenticação
Bearer {seutokenaqui}
Payload
{
"id": 148,
"name": "Proposta ao Interessado",
"message": "Enviamos a Proposta em PDF",
"etapadofunil": "Proposta Enviada",
"produto": "Plano Pro",
"valor": "3000.00",
"free1": "Adcional 1",
"free2": "Adcional 2",
"free3": "Adcional 3",
"free4": "Adcional 4",
"tagIds": [1, 3, 5]
}
➡️ “id”: ID da oportunidade a ser atualizada.
➡️ “name”: Nome da Oportunidade.
➡️ “message”: Informações adicionais sobre a oportunidade.
➡️ “etapadofunil”: Nome da Etapa do Funil.
➡️ “produto”: Nome do Produto.
➡️ “valor”: Valor no formato decimal (onde os centavos são representados após o “ponto”).
➡️ “free1”: Informações do Campo Livre 1.
➡️ “free2”: Informações do Campo Livre 2.
➡️ “free3”: Informações do Campo Livre 3.
➡️ “free4”: Informações do Campo Livre 4.
➡️ “tagsIds”: Array de ID de tags de CRM.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/oportunidade',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'PUT',
CURLOPT_POSTFIELDS =>'{
"id": 148,
"name": "Proposta ao Interessado",
"message": "Enviamos a Proposta em PDF",
"etapadofunil": "Proposta Enviada",
"produto": "Plano Pro",
"valor": "3000.00",
"free1": "Adcional 1",
"free2": "Adcional 2",
"free3": "Adcional 3",
"free4": "Adcional 4",
"tagIds": [1, 3, 5]
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Deletar Oportunidade

- URL: `https://help.resolv.chat/principal/apis/crm/api-deletar-oportunidade/`
- Breadcrumb: `Principal > APIs > CRM > API Deletar Oportunidade`
- ID: `29477`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `DELETE`
- URLs detectadas:
  - `https://api.resolv.chat/api/oportunidade`
- Paths detectados:
  - `/api/oportunidade`
- Auth Bearer citada: `True`
- Campos JSON detectados: `id`

### Resumo / excerpt

🧩 Deletar uma oportunidade permanentemente. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/oportunidade Método DELETE Autenticação Bearer {seutokenaqui} Payload { “id”: 147 } id: id da oportunidade. APIUtilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração. ‘https:///api/oportunidade’, CURLOPT_RETURNTRANSFER => true, CURLOPT_ENCODING => ”, CURLOPT_MAXREDIRS => 10, CURLOPT_TIMEOUT […]

### Conteúdo integral extraído

🧩 Deletar uma oportunidade permanentemente.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/oportunidade
Método
DELETE
Autenticação
Bearer {seutokenaqui}
Payload
{
"id": 147
}
id: id da oportunidade.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/oportunidade',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'DELETE',
CURLOPT_POSTFIELDS =>'{
"id": 147
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Criar Produto

- URL: `https://help.resolv.chat/principal/apis/crm/api-criar-produto/`
- Breadcrumb: `Principal > APIs > CRM > API Criar Produto`
- ID: `29519`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/products/`
- Paths detectados:
  - `/api/products/`
- Auth Bearer citada: `True`
- Campos JSON detectados: `description`, `details`, `imageUrl`, `name`, `price`

### Resumo / excerpt

🧩 Cria um novo produto no catálogo da empresa. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/products/ Método POST Autenticação Bearer {seutokenaqui} Payload { “name”: “Consultoria Premium”, “price”: 1500.00, “description”: “Consultoria personalizada para empresas”, “details”: “Inclui 10 horas mensais, relatórios detalhados e acompanhamento semanal.”, “imageUrl”: “https://meusite.com/imagens/consultoria.jpg” } ➡️ “name”: Nome do produto. […]

### Conteúdo integral extraído

🧩 Cria um novo produto no catálogo da empresa.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/products/
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"name": "Consultoria Premium",
"price": 1500.00,
"description": "Consultoria personalizada para empresas",
"details": "Inclui 10 horas mensais, relatórios detalhados e acompanhamento semanal.",
"imageUrl": "https://meusite.com/imagens/consultoria.jpg"
}
➡️ “name”: Nome do produto. Obrigatório.
➡️ “price”: Preço do produto em formato decimal. (onde os centavos são representados após o “ponto”). Ex: 1500.00 . Obrigatório.
➡️ “description”: Descrição curta do produto.
➡️ “details”: Detalhes completos ou especificações do produto.
➡️ “imageUrl”: URL da imagem do produto.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/products/',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"name": "Consultoria Premium",
"price": 1500.00,
"description": "Consultoria personalizada para empresas",
"details": "Inclui 10 horas mensais, relatórios detalhados e acompanhamento semanal.",
"imageUrl": "https://meusite.com/imagens/consultoria.jpg"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Obter Produtos

- URL: `https://help.resolv.chat/principal/apis/crm/api-obter-produtos/`
- Breadcrumb: `Principal > APIs > CRM > API Obter Produtos`
- ID: `29520`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `GET`
- URLs detectadas:
  - `https://api.resolv.chat/products/list`
- Auth Bearer citada: `True`

### Resumo / excerpt

🧩 Obter todos os produtos do catálogo da empresa. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///products/list Método GET Autenticação Bearer {seutokenaqui} Payload // sem payload ➡️ sem payload APIUtilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração. ‘https:///products/list’, CURLOPT_RETURNTRANSFER => true, CURLOPT_ENCODING => ”, CURLOPT_MAXREDIRS => […]

### Conteúdo integral extraído

🧩 Obter todos os produtos do catálogo da empresa.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/products/list
Método
GET
Autenticação
Bearer {seutokenaqui}
Payload
// sem payload
➡️ sem payload
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/products/list',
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

## API Obter Produto por ID

- URL: `https://help.resolv.chat/principal/apis/crm/api-obter-produto-por-id/`
- Breadcrumb: `Principal > APIs > CRM > API Obter Produto por ID`
- ID: `29521`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `GET`
- URLs detectadas:
  - `https://api.resolv.chat/products/details`
- Auth Bearer citada: `True`
- Campos JSON detectados: `id`

### Resumo / excerpt

🧩 Obter os dados de um produto específico pelo ID. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///products/details Método GET Autenticação Bearer {seutokenaqui} Payload { “id”: 7 } ➡️ “id”: ID do produto a ser consultado. APIUtilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração. ‘https:///products/details’, CURLOPT_RETURNTRANSFER […]

### Conteúdo integral extraído

🧩 Obter os dados de um produto específico pelo ID.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/products/details
Método
GET
Autenticação
Bearer {seutokenaqui}
Payload
{
"id": 7
}
➡️ “ id”: ID do produto a ser consultado.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/products/details',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'GET',
CURLOPT_POSTFIELDS =>'{
"id": 7
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Atualizar Produto

- URL: `https://help.resolv.chat/principal/apis/crm/api-atualizar-produto/`
- Breadcrumb: `Principal > APIs > CRM > API Atualizar Produto`
- ID: `29522`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `PUT`
- URLs detectadas:
  - `https://api.resolv.chat/api/products`
- Paths detectados:
  - `/api/products`
- Auth Bearer citada: `True`
- Campos JSON detectados: `description`, `details`, `id`, `imageUrl`, `name`, `price`

### Resumo / excerpt

🧩 Atualiza os dados de um produto existente no catálogo. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/products Método PUT Autenticação Bearer {seutokenaqui} Payload { “id”: 9, “name”: “Consultoria Premium”, “price”: 1800.00, “description”: “Consultoria personalizada para empresas – versão 2026”, “details”: “Inclui 10 horas mensais, relatórios detalhados e acompanhamento semanal.”, “imageUrl”: “https://meusite.com/imagens/consultoria.jpg” […]

### Conteúdo integral extraído

🧩 Atualiza os dados de um produto existente no catálogo.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/products
Método
PUT
Autenticação
Bearer {seutokenaqui}
Payload
{
"id": 9,
"name": "Consultoria Premium",
"price": 1800.00,
"description": "Consultoria personalizada para empresas - versão 2026",
"details": "Inclui 10 horas mensais, relatórios detalhados e acompanhamento semanal.",
"imageUrl": "https://meusite.com/imagens/consultoria.jpg"
}
➡️ “id”: ID do produto a ser atualizado.
➡️ “name”: Novo nome do produto.
➡️ “price”: Novo preço em formato decimal (onde os centavos são representados após o “ponto”). Ex: 1800.00 .
➡️ “description”: Nova descrição curta do produto.
➡️ “details”: Novos detalhes ou especificações do produto.
➡️ “imageUrl”: Nova URL da imagem do produto.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/products',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'PUT',
CURLOPT_POSTFIELDS =>'{
"id": 9,
"name": "Consultoria Premium",
"price": 1800.00,
"description": "Consultoria personalizada para empresas - versão 2026",
"details": "Inclui 10 horas mensais, relatórios detalhados e acompanhamento semanal.",
"imageUrl": "https://meusite.com/imagens/consultoria.jpg"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Deletar Produto

- URL: `https://help.resolv.chat/principal/apis/crm/api-deletar-produto/`
- Breadcrumb: `Principal > APIs > CRM > API Deletar Produto`
- ID: `29523`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `DELETE`
- URLs detectadas:
  - `https://api.resolv.chat/api/products`
- Paths detectados:
  - `/api/products`
- Auth Bearer citada: `True`
- Campos JSON detectados: `id`

### Resumo / excerpt

🧩 Delete permanentemente um produto do catálogo. API: Todas Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/products Método DELETE Autenticação Bearer {seutokenaqui} Payload { “id”: 31 } ➡️ “id”: ID do produto a ser removido. ⚠️ A exclusão é permanente e não pode ser desfeita. APIUtilize o código em requisições HTTPS com ferramentas como cURL […]

### Conteúdo integral extraído

🧩 Delete permanentemente um produto do catálogo.
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/products
Método
DELETE
Autenticação
Bearer {seutokenaqui}
Payload
{
"id": 31
}
➡️ “id”: ID do produto a ser removido.
⚠️ A exclusão é permanente e não pode ser desfeita.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/products',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'DELETE',
CURLOPT_POSTFIELDS =>'{
"id": 31
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
