# APIs — * Conteúdos sobre APIs

Documentos nesta seção: **6**

## Índice

- *** Conteúdos sobre APIs** — Método: `—` — Endpoint/URL: `—`
- **Mapa de API** — Método: `—` — Endpoint/URL: `—`
- **API x Webhook** — Método: `POST` — Endpoint/URL: `—`
- **Estrutura de API** — Método: `GET, POST, PUT, DELETE` — Endpoint/URL: `/api/messages/send, /api/whatsapp-status`
- **Bibliotecas** — Método: `—` — Endpoint/URL: `—`
- **Retornos de API** — Método: `—` — Endpoint/URL: `—`

## * Conteúdos sobre APIs

- URL: `https://help.resolv.chat/principal/apis/conteudos-sobre-apis/`
- Breadcrumb: `Principal > APIs > * Conteúdos sobre APIs`
- ID: `22712`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Conteúdo integral extraído

_Sem conteúdo textual extraído._

## Mapa de API

- URL: `https://help.resolv.chat/principal/apis/conteudos-sobre-apis/mapa-de-api/`
- Breadcrumb: `Principal > APIs > * Conteúdos sobre APIs > Mapa de API`
- ID: `17587`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Resumo / excerpt

The content outlines message, ticket, contact, team, and connection management features like creating, obtaining, updating, and deleting messages, tickets, contacts, and tickets. It also covers extras like office hours, call functions, and message templates for different platforms. Ticket and contact details are specified in structured data format for reference and management.

### Conteúdo integral extraído

Mensagens
Simular: Digitando… | Digitando Pro | Gravando… | Gravando Pro
Criar Mensagem: Texto | Interna | Grupos | Lista | Flowbuilder | Typebot | Agendada | Contato | Imagem | Áudio | Vídeo | PDF | Arquivo
Obter Mensagem Única: Não
Obter Mensagens: Por Protocolo | Por período: Não
Atualizar Mensagem: Não
Deletar Mensagem Única: Não | Agendada
Deletar todas Mensagens: Não
Tickets
Criar Tickets
Obter Ticket Único
Obter Tickets de um Contato
Atualizar Ticket | Atualizar Tags
Deletar Ticket Único: Não | Encerrar Ticket
Deletar todos Tickets: Não
Transferir Tickets para uma Fila
Transferir Tickets entre Conexões
Contatos
Criar Contato | Criar Contato com Validação
Obter um Contato | Validar Contato
Obter todos Contatos | Obter Contatos Por tag
Atualizar Contato
Deletar Contato Único: Não
Deletar Todos Contatos
Equipe
Transferir Tickets entre Conexões
Conexões
Status das Conexões
Reiniciar Conexões
Extras
Horário de Expediente de uma Fila
Ligações (Somente Chamar)
OFICIAL
Envio de Mensagem | Template Sem Variável | Template Com Variável | Template Customizado
WHATSMEOW
Mensagem | Imagem Base64 | Imagem Base64
Payloads de Resposta
CONTATO
Id do Contato (lead)
Mensagem de Texto (ticket.contact.id)
Nome do Contato (lead)
Mensagem de Texto (ticket.contact.name)
WhatsApp do Contato (lead)
Mensagem de Texto (ticket.contact.number)
Email do Contato (lead)
Mensagem de Texto (ticket.contact.email)
TICKET
Id do Ticket
Mensagem de Texto (ticket.id)
Status do Ticket
Mensagem de Texto (ticket.status)
Protocolo do Ticket
Mensagem de Texto (ticket.protocolo)
Última Mensagem do Ticket
Mensagem de Texto (ticket.lastMessage)
Id do Atendente do Ticket
Mensagem de Texto (ticket.user.id)
Nome do Atendente do Ticket
Mensagem de Texto (ticket.user.name)
WhatsApp do Atendente do Ticket
Mensagem de Texto (ticket.user.number)
TAG
Id do Tag
Mensagem de Texto (ticket.tags.id)
Nome da Tag
Mensagem de Texto (ticket.tags.name)
FILA
Id da Fila
Mensagem de Texto (ticket.queue.id)
Nome da Fila
Mensagem de Texto (ticket.queue.name)
CONEXÃO
Id da Conexão
Mensagem de Texto (ticket.whatsapp.id)
Status das Conexões (id)
Nome da Conexão
Mensagem de Texto (ticket.whatsapp.name)
Status das Conexões (name)
Status da Conexão
Mensagem de Texto (ticket.whatsapp.status)
Status das Conexões (status)
Token da Conexão
Mensagem de Texto (ticket.whatsapp.token)
Status das Conexões (token)
Url Webhook da Conexão
Mensagem de Texto (ticket.whatsapp.webhook)
Status das Conexões (webhook)
Número WhatsApp da Conexão
Status das Conexões (number)
Canal da Conexão
Mensagem de Texto (ticket.whatsapp.channel)
Status das Conexões (channel)
Filas da Conexão
Status das Conexões (queues [array])
EMPRESA
Id da Empresa
Mensagem de Texto (ticket.companyId)
Status das Conexões (company.id)
Nome da Empresa
Mensagem de Texto (ticket.company.name)
Status das Conexões (company.name)

## API x Webhook

- URL: `https://help.resolv.chat/principal/apis/conteudos-sobre-apis/api-x-webhook/`
- Breadcrumb: `Principal > APIs > * Conteúdos sobre APIs > API x Webhook`
- ID: `18358`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- Auth Bearer citada: `False`

### Resumo / excerpt

API e Webhook são utilizados para comunicação entre sistemas, mas de maneiras distintas. Enquanto a API é usada para solicitar ativamente informações de outro sistema, o Webhook notifica automaticamente quando um evento ocorre. A API é como pedir um prato em um restaurante, enquanto o Webhook é como receber uma entrega de pizza sem ligar para perguntar.

### Conteúdo integral extraído

API e Webhook são frequentemente comparados, pois ambos são usados para comunicação entre sistemas , mas funcionam de maneiras diferentes.
✅ API é utilizada para fazer uma requisição a outro sistema de forma ativa , enviando uma solicitação para um endpoint (URL) e recebendo uma resposta no momento da requisição.
✅ Webhook é utilizado para notificar outro sistema automaticamente (via um endpoint/URL ) quando um evento acontece , sem necessidade de uma requisição prévia.
API (Application Programming Interface)
🔑 É um conjunto de regras e definições que permite que um sistema se comunique com outro em um momento específico.
Funciona por meio de requisições e respostas (geralmente via HTTP).
O cliente (aplicação que deseja informações) precisa chamar a API para obter dados ou executar uma ação.
📌 Analogia
API é como um restaurante. Você (cliente) pede um prato (requisição) ao garçom e ele traz a comida (resposta).
Exemplos práticos de API
Um sistema externo chamar a nossa API para enviar uma mensagem de texto.
Um sistema externo consultar nossa API Status da Conexão para verificar o status dentro de nosso sistema.
Um sistema externo consultar nossa API de mensagens de um protocolo para fazer um resumo do atendimento.
Webhook
🔑 É um mecanismo de notificações automáticas enviadas de um sistema para outro quando um evento acontece.
Funciona via requisições HTTP POST para um endpoint previamente configurado.
Em vez de o cliente ficar chamando uma API para verificar se há novidades ( polling ), o webhook envia a informação assim que ela estiver disponível.
📌 Analogia
Webhook é como uma entrega de pizza. Você faz o pedido e apenas aguarda. Quando a pizza estiver pronta, o entregador vai até sua casa sem você precisar ficar ligando ( polling ) para perguntar.
Exemplos práticos de Webhook
Toda vez que um mensagem é enviada ou recebida, nosso Webhook dispara um aviso para uma URL externa definida no Menu Conexões.
O Asaas notificar nosso endpoint/url do webhook-trigger quando receber um pagamento, iniciando assim um fluxo do flowbuilder.
Uma plataforma de cursos notificar nosso endpoint/url do webhook-trigger quando o usuário completar uma aula ou módulo.
Principais Diferenças
Característica API Webhook
Definição É usada para buscar ou enviar dados de forma ativa para outro sistema. É usada para receber dados automaticamente quando um evento ocorre.
Quem inicia? O cliente precisa chamar O servidor envia automaticamente
Como? O sistema A faz uma requisição para o sistema B e aguarda a resposta . O sistema B notifica automaticamente o sistema A quando algo acontece.
Quando? Quando o sistema A solicita (ativa). Assim que um evento ocorre (passiva).
Exemplo Buscar preço do Bitcoin em uma API Receber uma notificação quando o preço do Bitcoin mudar
Analogia Você liga para uma pizzaria e pede uma pizza. A pizzaria te liga quando a pizza sai para entrega.

## Estrutura de API

- URL: `https://help.resolv.chat/principal/apis/conteudos-sobre-apis/estrutura-de-api/`
- Breadcrumb: `Principal > APIs > * Conteúdos sobre APIs > Estrutura de API`
- ID: `18472`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `GET, POST, PUT, DELETE`
- Paths detectados:
  - `/api/messages/send`
  - `/api/whatsapp-status`
- Auth Bearer citada: `False`
- Campos JSON detectados: `body`, `casado`, `chave`, `filhos`, `idade`, `nome`, `nomes`, `number`, `openTicket`, `pessoa`, `queueId`

### Resumo / excerpt

Uma API é uma ponte entre sistemas que permite a troca eficiente de informações. Sua estrutura básica inclui: Endpoint (URL da API), Método HTTP (comandos de interação), Autenticação (para segurança) e Payloads (dados enviados/recebidos). Os payloads são em formato JSON, fácil de entender e processar, facilitando a comunicação entre sistemas.

### Conteúdo integral extraído

Em termos simples, uma API é como uma ponte entre dois sistemas diferentes. Ela permite que um sistema (como um aplicativo ou site) se comunique com outro sistema (a nossa plataforma por exemplo), trocando informações de forma rápida e eficiente.
Estrutura Básica de uma API
Para utilizar uma API (fazer uma requisição) é preciso conhecer sua estrutura básica.
✅ Endpoint
✅ Método HTTP
✅ Autenticação
✅ Payloads
{
url: 'https://{{backendURL}}/api/messages/send',
method: 'POST',
headers: {
'Content-Type': 'application/json',
'Authorization': 'Bearer {{connection_token}}'
},
data : {
"number": "{{number}}",
"openTicket": "0",
"queueId": "0",
"body": "{mensagem}"
}
};
1. Endpoint
O endpoint é a URL (endereço) que você usa para acessar a API.
Ou seja, toda API (assim como um site) está localizada em um endereço (url). O endpoint é o nome dado a esse endereço.
📌 Cada funcionalidade da API terá seu próprio endpoint .
Por exemplo, se você quiser enviar uma mensagem em nosso sistema, deve acessar o endpoint:
https://{BACKEND_URL}/api/messages/send
E se você deseja monitorar o status de suas conexão , vai realizar uma chamada para o endpoint:
https://{BACKEND_URL}/api/whatsapp-status
Esse endpoint seria o local em que a API vai “ouvir” as requisições. Quando você enviar informações (dados) para a API através de uma solicitação, ela vai receber e processar esses dados para realizar a ação desejada.
2. Métodos HTTP
Os métodos HTTP são os comandos que você usa para interagir com a API. Os mais comuns são:
GET : Usado para buscar ou obter dados.
POST : Usado para enviar ou criar novos dados.
PUT : Usado para atualizar dados existentes.
DELETE : Usado para excluir dados.
📌 Mas não se preocupe!
O programador da API é quem define qual método utilizar em cada caso.
Portanto, para fazer uma requisição de uma API, se preocupe apenas em seguir o método recomendado pela documentação.
Se o método indicado for POST, use POST. Se for GET, use GET, e assim por diante.
Simples assim!
3. Autenticação
A autenticação é utilizada para garantir segurança à API.
Nem toda API requer autenticação, mas a que exige pode ser por diferentes razões:
Garantir que apenas usuários autorizados possam acessar determinadas funcionalidades
Identificar quem está realizando a requisição, para fornecer a resposta adequada.
📌 Em nossas APIs, solicitamos o envio do TOKEN da conexão.
Esse TOKEN nos permite validar sua autorização para utilizar a API e também nos informa qual conexão você deseja usar ao acessar o endpoint.
Por exemplo, ao utilizar a API de envio de mensagens, o Token informado será utilizado para identificar a conexão correspondente, que será a responsável pelo envio da mensagem.
4. Payloads
Os payloads são os dados enviados e recebidos durante a comunicação entre os sistemas via API.”
☑️ Request Payload (Payload de Requisição)
São os dados enviados para a API.
Algumas APIs exigem que dados específicos sejam enviados para garantir que a requisição funcione corretamente.
Por exemplo: ao utilizar uma API para enviar uma mensagem de texto em nossa plataforma, você precisa fornecer dados (payload) dizendo qual será a mensagem 😄
Outras APIs não precisam que
Porém, outras APIs não exigem envio de dados, como a API de status de conexão. Ao consultar seu endpoint, ela já sabe o que fazer e apenas retorna uma resposta (payload de resposta).
☑️ Response Payload (Payload de Resposta)
São os dados retornados pela API.
Através desses dados, você pode processar as informações recebidas, como confirmar o sucesso da operação, obter resultados de uma consulta ou receber dados atualizados. O payload de resposta é a chave para entender o que aconteceu após a requisição ser realizada.
Os payloads são enviados e recebidos em formato JSON.
📌 Formato JSON
JavaScript Object Notation (JSON) é um formato leve, de fácil leitura e escrita, usado para troca de dados entre sistemas (compatível com diferentes linguagens de programação).
O JSON pode ser lido por máquinas e facilmente interpretado por humanos, devido a sua simplicidade.
ESTRUTURA DO JSON
Objetos : Representados por um par de chaves { }
, os objetos no JSON podem conter pares de chave-valor, seguindo a seguinte sintaxe:
{
"chave": "valor"
}
Havendo mais propriedades desse objeto, podemos separar esses pares com vírgula, por exemplo:
{
"nome": "João",
"idade": 30,
"casado": true
}
Arrays : Representados por colchetes [ ]
, os arrays são listas ordenadas de valores. Eles podem conter objetos, números, strings ou outros arrays. Exemplo:
{
"nomes": ["João", "Maria", "José"]
}
Vamos agora para um exemplo mais completo de uma estrutura JSON
{
"pessoa": {
"nome": "João",
"idade": 30,
"casado": true,
"filhos": [
{
"nome": "Ana",
"idade": 5
},
{
"nome": "Carlos",
"idade": 3
}
]
}
Objeto : O JSON acima tem um objeto principal representado por { }
, com a chave "pessoa"
.
Chaves e Valores : Dentro do objeto "pessoa"
, temos várias chaves como "nome"
, "idade"
, e "casado"
, e seus respectivos valores.
Arrays : A chave "filhos"
contém um array [ ]
com dois objetos representando os filhos, cada um com nome e idade.
Essa estrutura simples e organizada facilita tanto a leitura humana quanto a manipulação por sistemas.

## Bibliotecas

- URL: `https://help.resolv.chat/principal/apis/conteudos-sobre-apis/bibliotecas/`
- Breadcrumb: `Principal > APIs > * Conteúdos sobre APIs > Bibliotecas`
- ID: `19845`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Resumo / excerpt

The content outlines different messaging options such as text, internal, group messages, and more, with indications of availability for features like recording, buttons, and use of Flowbuilder. The excerpt provides a snapshot of the messaging capabilities, showing options like text messages, group messages, and the use of Botões.

### Conteúdo integral extraído

🧩 Nosso sistema permite o uso de 3 tipos de bibliotecas (libs) de API do WhatsApp.
☑️ Lib Pro (API QR Code)
☑️ Lib Básica (API QR Code)
☑️ Lib Meta (API Oficial)
Veja abaixo quais chamadas APIs nosso sistema possui para cada tipo de Lib:
MENSAGEM
Pro
Básica
Meta
Digitando
✔️
❌
Gravando
✔️
❌
Mensagem de Texto
✔️
Mensagem Interna
✔️
Mensagem para Grupos
✔️
❌
Mensagem de Lista
✔️
❌
Mensagem via Flowbuilder
✔️
Typebot
✔️
Criar Agendamento
✔️
Deletar Agendamento
✔️
Enviar Contato
❌
✔️
❌
Obter uma Mensagem
❌
Obter Mensagem por Período
❌
Obter Mensagens por Protocolo
✔️
Atualizar Mensagem
❌
Deletar Mensagem
❌
Botões
✔️
❌
Mídias
Pro
Básica
Meta
Enviar Imagem, Áudio, Vídeo ou PDF por URL
✔️
❌
Enviar Imagem, Áudio, Vídeo ou PDF para GRUPO por URL
✔️
❌
Enviar Áudio Base64
✔️
❌
Enviar Arquivo Upload
✔️
❌
TICKET
Pro
Básica
Meta
Criar Ticket
✔️
Obter um Ticket
✔️
Obter Tickets
✔️
Obter Tickets do Contato
✔️
Atualizar Tickets
✔️
Deletar Tickets
❌
Atualizar Tags
✔️
Encerrar Ticket
✔️
Encerrar Tickets em Massa
✔️
Encerrar Tickets por dias de Inatividade
✔️
Transferir Tickets para uma Fila
✔️
Transferir Tickets entre Conexões
✔️
CONTATOS
Pro
Básica
Meta
Criar Contato
✔️
Criar contato (com validação)
✔️
❌
Validar Contato
✔️
❌
Obter Contato por Nº
✔️
Obter Contato por Tag
✔️
Obter Contatos
✔️
Atualizar Contato por ID
✔️
Atualizar Contato por Nº
❌
Deletar um Contato
❌
Deletar TODOS os Contatos
✔️
CONEXÕES
Pro
Básica
Meta
Criar Conexão
✔️
❌
Obter QR Code
✔️
❌
Status da Conexões
✔️
Reiniciar Conexões
✔️
FILAS
Pro
Básica
Meta
Obter Filas da Empresa
✔️
EQUIPE
Pro
Básica
Meta
Obter Usuários da Empresa
✔️
Transferir Carteira de Clientes
✔️
TAREFAS
Pro
Básica
Meta
Criar Tarefa
✔️
Obter uma Tarefa
✔️
Obter Tarefas
✔️
Finalizar uma Tarefa
✔️
EXTRAS
Pro
Básica
Meta
Enviar Status de Texto
✔️
❌
Enviar Status de Imagem
✔️
❌
Enviar Status de Vídeo
✔️
❌
Horário de Expediente
✔️
Ligação (somente chamar)
❌
✔️
❌

## Retornos de API

- URL: `https://help.resolv.chat/principal/apis/conteudos-sobre-apis/retornos-de-api/`
- Breadcrumb: `Principal > APIs > * Conteúdos sobre APIs > Retornos de API`
- ID: `18338`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Resumo / excerpt

This content outlines various response payloads for contact, ticket, tag, queue, connection, and company information. It includes data such as contact details, ticket status, connection statuses, and company information, each with corresponding message text fields.

### Conteúdo integral extraído

Payloads de Resposta
CONTATO
Id do Contato (lead)
Mensagem de Texto (ticket.contact.id)
Nome do Contato (lead)
Mensagem de Texto (ticket.contact.name)
WhatsApp do Contato (lead)
Mensagem de Texto (ticket.contact.number)
Email do Contato (lead)
Mensagem de Texto (ticket.contact.email)
TICKET
Id do Ticket
Mensagem de Texto (ticket.id)
Status do Ticket
Mensagem de Texto (ticket.status)
Protocolo do Ticket
Mensagem de Texto (ticket.protocolo)
Última Mensagem do Ticket
Mensagem de Texto (ticket.lastMessage)
Id do Atendente do Ticket
Mensagem de Texto (ticket.user.id)
Nome do Atendente do Ticket
Mensagem de Texto (ticket.user.name)
WhatsApp do Atendente do Ticket
Mensagem de Texto (ticket.user.number)
TAG
Id do Tag
Mensagem de Texto (ticket.tags.id)
Nome da Tag
Mensagem de Texto (ticket.tags.name)
FILA
Id da Fila
Mensagem de Texto (ticket.queue.id)
Nome da Fila
Mensagem de Texto (ticket.queue.name)
CONEXÃO
Id da Conexão
Mensagem de Texto (ticket.whatsapp.id)
Status das Conexões (id)
Nome da Conexão
Mensagem de Texto (ticket.whatsapp.name)
Status das Conexões (name)
Status da Conexão
Mensagem de Texto (ticket.whatsapp.status)
Status das Conexões (status)
Token da Conexão
Mensagem de Texto (ticket.whatsapp.token)
Status das Conexões (token)
Url Webhook da Conexão
Mensagem de Texto (ticket.whatsapp.webhook)
Status das Conexões (webhook)
Número WhatsApp da Conexão
Status das Conexões (number)
Canal da Conexão
Mensagem de Texto (ticket.whatsapp.channel)
Status das Conexões (channel)
Filas da Conexão
Status das Conexões (queues [array])
EMPRESA
Id da Empresa
Mensagem de Texto (ticket.companyId)
Status das Conexões (company.id)
Nome da Empresa
Mensagem de Texto (ticket.company.name)
Status das Conexões (company.name)
