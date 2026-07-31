# 21 — APIs Resolv Chat — endpoint por endpoint

Total de documentos API processados: **128**.

Este arquivo é a referência compacta e operacional por endpoint. Para texto integral, consulte `docs/apis/*.md` ou `docs/02-apis.md`.

## Índice rápido

| Seção | Artigo | API | Método | Endpoint/URL |
|---|---|---|---|---|
| * Conteúdos sobre APIs | * Conteúdos sobre APIs | — | — | — |
| * Conteúdos sobre APIs | Mapa de API | — | — | — |
| * Conteúdos sobre APIs | API x Webhook | — | POST | — |
| * Conteúdos sobre APIs | Estrutura de API | — | GET, POST, PUT, DELETE | /api/messages/send, /api/whatsapp-status |
| * Conteúdos sobre APIs | Bibliotecas | — | — | — |
| * Conteúdos sobre APIs | Retornos de API | — | — | — |
| * Pré-Requisitos APIs | * Pré-Requisitos APIs | — | — | — |
| API WhatsMeow v1 – Depreciada | API WhatsMeow v1 – Depreciada | — | — | — |
| API WhatsMeow v1 – Depreciada | API Mensagem de Texto | WhatsMeow | POST | https://api.resolv.chat/api/messages/whatsmeow/sendText |
| API WhatsMeow v1 – Depreciada | API Enviar Imagem Base64 | WhatsMeow | POST | https://api.resolv.chat/api/messages/whatsmeow/sendImage64 |
| API WhatsMeow v1 – Depreciada | API Enviar Áudio Base64 | WhatsMeow | POST | https://api.resolv.chat/api/messages/whatsmeow/sendAudio64 |
| Botões no WhatsApp | Botões no WhatsApp | — | — | — |
| Botões no WhatsApp | * Pré-Requisitos Botões | — | — | — |
| Botões no WhatsApp | API Botão Carrossel | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendCarousel |
| Botões no WhatsApp | API Botão Copia e Cola | Baileys | POST | https://api.resolv.chat/api/messages/sendCopyPaste |
| Botões no WhatsApp | API Botão Copia e Cola | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO |
| Botões no WhatsApp | API Botão URL | Baileys | POST | https://api.resolv.chat/api/messages/sendURLBTN |
| Botões no WhatsApp | API Botão URL | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO |
| Botões no WhatsApp | API Oficial Botão URL | Oficial | POST | https://api.resolv.chat/api/messages/sendCTAURL |
| Botões no WhatsApp | API Botão Quick Reply | Baileys | POST | https://api.resolv.chat/api/messages/sendBTN2 |
| Botões no WhatsApp | API Botão Quick Reply | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO |
| Botões no WhatsApp | API Oficial Botão Quick Reply | Oficial | POST | https://api.resolv.chat/api/messages/sendInteractive |
| Botões no WhatsApp | API Botão Ligação | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO |
| Botões no WhatsApp | API Botão Pix | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO |
| CRM | CRM | — | — | — |
| CRM | API Criar Oportunidade | Todas | POST | https://api.resolv.chat/api/oportunidade |
| CRM | API Atualizar Oportunidade | Todas | PUT | https://api.resolv.chat/api/oportunidade |
| CRM | API Deletar Oportunidade | Todas | DELETE | https://api.resolv.chat/api/oportunidade |
| CRM | API Criar Produto | Todas | POST | https://api.resolv.chat/api/products/ |
| CRM | API Obter Produtos | Todas | GET | https://api.resolv.chat/products/list |
| CRM | API Obter Produto por ID | Todas | GET | https://api.resolv.chat/products/details |
| CRM | API Atualizar Produto | Todas | PUT | https://api.resolv.chat/api/products |
| CRM | API Deletar Produto | Todas | DELETE | https://api.resolv.chat/api/products |
| Conexões | Conexões | — | — | — |
| Conexões | API Criar Conexão | — | POST | https://api.resolv.chat/api/nova-conexao |
| Conexões | API Obter QR Code | — | POST | https://api.resolv.chat/api/whatsappqrcodepro |
| Conexões | API Status das Conexões | Todas | POST | https://api.resolv.chat/api/whatsapp-status |
| Conexões | API Reiniciar Conexões | Todas | POST | https://api.resolv.chat/api/whatsapp-restart, https://api.resolv.chat/api/whatsapp-restart/ |
| Contatos | Contatos | — | — | — |
| Contatos | API Criar Contato | Todas | POST | https://api.resolv.chat/api/contacts |
| Contatos | API Criar Contato (com validação) | Básica, Pro | POST | https://api.resolv.chat/api/contactswv |
| Contatos | API Validar Contato | Básica, Pro | POST | https://api.resolv.chat/api/isValid |
| Contatos | Obter um Contato | Todas | GET | https://api.resolv.chat/api/contacts/single |
| Contatos | API Obter Contatos | Todas | GET | https://api.resolv.chat/api/contacts/all |
| Contatos | API Obter Contatos por Tag | Todas | GET | https://api.resolv.chat/api/contacts/findbytag |
| Contatos | API Atualizar Contato | Todas | POST | https://api.resolv.chat/api/contact/update |
| Contatos | API Deletar TODOS os Contatos | Todas | DELETE | https://api.resolv.chat/contacts-delete |
| Equipe | Equipe | — | — | — |
| Equipe | API Obter Usuários da Empresa | Todas | GET | https://api.resolv.chat/api/company/users |
| Equipe | API Transferir Carteira de Clientes | Todas | POST | https://api.resolv.chat/api/contacts/changecarteira |
| Extras | Extras | — | — | — |
| Extras | API Enviar Status de Texto | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendTextStatus |
| Extras | API Enviar Status de Imagem | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendImageStatus |
| Extras | API Enviar Status de Vídeo | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendVideoStatus |
| Extras | API Horário de Expediente | Todas | POST | https://api.resolv.chat/api/queue |
| Extras | API Ligação (Somente Chamar) | Básica | POST | https://api.resolv.chat/api/messages/callOffer |
| FAQ API | FAQ API | — | GET, POST, PUT, DELETE | /api/tickets/updateAPI, /api/{recurso} |
| Filas | Filas | — | — | — |
| Filas | API Obter Filas da Empresa | Todas | GET | https://api.resolv.chat/api/company/queues |
| Mensagem | Mensagem | — | — | — |
| Mensagem | API Digitando… | Básica | POST | https://api.resolv.chat/api/messages/isTyping |
| Mensagem | API Digitando…. | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendComposingPRO |
| Mensagem | API Gravando… | Básica | POST | https://api.resolv.chat/api/messages/isRecording |
| Mensagem | API Gravando…. | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendComposingPRO |
| Mensagem | API Mensagem de Texto | Básica, Pro | POST | https://api.resolv.chat/api/messages/send |
| Mensagem | API Mensagem de Texto via LID | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendTextPROLid |
| Mensagem | API Web Mensagem de Texto | WebChat | POST | https://api.resolv.chat/api/webchat/messages/send |
| Mensagem | API Oficial Mensagem | Oficial | POST | https://api.resolv.chat/api/messages/sendOfficialData |
| Mensagem | API Oficial Mensagem Template | Oficial | POST | https://api.resolv.chat/api/messages/sendMetaCustom |
| Mensagem | API Oficial Mensagem Template sem variável | Oficial | POST | https://api.resolv.chat/api/messages/sendMetaCustom |
| Mensagem | API Oficial Template sem variável (Hub) | Oficial Hub | POST | https://api.resolv.chat/api/messages/sendOfficial |
| Mensagem | API Oficial Template com variável (Hub) | Oficial Hub | POST | https://api.resolv.chat/api/messages/sendOfficial |
| Mensagem | API Oficial Template Customizado (Hub) | Oficial Hub | POST | https://api.resolv.chat/api/messages/sendOfficialCustom |
| Mensagem | API Mensagem Interna | Todas | POST | https://api.resolv.chat/api/messages/internal/send |
| Mensagem | API Mensagem para Grupos | Básica | POST | https://api.resolv.chat/api/messages/sendGroup |
| Mensagem | API Mensagem para Grupos | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendTextGroupPRO |
| Mensagem | API Mensagem de Lista | Básica | POST | https://api.resolv.chat/api/messages/sendList |
| Mensagem | API Mensagem de Lista | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendListPRO |
| Mensagem | API Oficial Mensagem de Lista | Oficial | POST | https://api.resolv.chat/api/messages/sendInteractive |
| Mensagem | API Mensagem via Flowbuilder | Todas | POST | https://api.resolv.chat/api/messages/flowbuilderStart |
| Mensagem | API Mensagem via Typebot | Todas | POST | https://api.resolv.chat/api/messages/typebotStart |
| Mensagem | API Criar Agendamento | Todas | POST | https://api.resolv.chat/api/schedules |
| Mensagem | API Deletar Agendamento | Todas | POST | https://api.resolv.chat/api/schedules/delete |
| Mensagem | API Enviar Contato | Básica | POST | https://api.resolv.chat/api/messages/sendContact |
| Mensagem | API Obter Mensagens por Protocolo | Todas | GET | https://api.resolv.chat/api/tickets/messages/6126, https://api.resolv.chat/api/tickets/messages/{protocol} |
| Mensagem | API Obter Mensagens Template Meta | Oficial | GET | https://api.resolv.chat/api/whatsapptemplates |
| Mídias | Mídias | — | — | — |
| Mídias | API Enviar Imagem por URL | Básica | POST | https://api.resolv.chat/api/messages/sendURLImage |
| Mídias | API Enviar Imagem por URL | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO |
| Mídias | API Oficial Enviar Imagem por URL | Oficial | POST | https://api.resolv.chat/api/messages/official/sendMediaByURL |
| Mídias | API Enviar Áudio por URL | Básica | POST | https://api.resolv.chat/api/messages/sendURLAudio |
| Mídias | API Enviar Áudio por URL | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO |
| Mídias | API Oficial Enviar Áudio por URL | Oficial | POST | https://api.resolv.chat/api/messages/official/sendMediaByURL |
| Mídias | API Enviar Áudio Base64 | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendBase64AudioWhatsmeowPRO |
| Mídias | API Enviar Vídeo por URL | Básica | POST | https://api.resolv.chat/api/messages/sendURLVideo |
| Mídias | API Enviar Vídeo por URL | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO |
| Mídias | API Oficial Enviar Vídeo por URL | Oficial | POST | https://api.resolv.chat/api/messages/official/sendMediaByURL |
| Mídias | API Enviar Documento por URL | Básica | POST | https://api.resolv.chat/api/messages/sendURLDocument |
| Mídias | API Enviar Documento por URL | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO |
| Mídias | API Oficial Enviar Documento por URL | Oficial | POST | https://api.resolv.chat/api/messages/official/sendMediaByURL |
| Mídias | API Enviar Arquivos | Básica, Pro | POST | https://api.resolv.chat/api/messages/send |
| Mídias | API Web Enviar Arquivos | WebChat | POST | https://api.resolv.chat/api/webchat/messages/send |
| Mídias | API Enviar Imagem por URL para Grupos | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO |
| Mídias | API Enviar Áudio por URL para Grupos | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO |
| Mídias | API Enviar Vídeo por URL para Grupos | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO |
| Mídias | API Enviar Documento por URL para Grupos | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO |
| Mídias | API Enviar Arquivos por URL para Grupos | — | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO |
| Principal | APIs | — | — | — |
| Tags | Tags | — | — | — |
| Tags | API Obter Tags da Empresa | Todas | GET | https://api.resolv.chat/api/tags |
| Tarefas | Tarefas | — | — | — |
| Tarefas | API Criar Tarefa | Todas | POST | https://api.resolv.chat/api/tasks/create |
| Tarefas | API Obter uma Tarefa | — | — | — |
| Tarefas | API Obter Tarefas | Todas | GET | https://api.resolv.chat/api/tasks/list?status=&priority=medium&userId= |
| Tarefas | API Finalizar Tarefa | — | — | — |
| Ticket | Ticket | — | — | — |
| Ticket | API Criar Ticket | Todas | POST | https://api.resolv.chat/api/tickets/createTicketAPI |
| Ticket | API Obter um Ticket | Todas | POST | https://api.resolv.chat/api/tickets/updateAPI |
| Ticket | API Obter Tickets | Todas | GET | https://api.resolv.chat/api/tickets/get |
| Ticket | API Obter Tickets do Contato | Todas | GET | https://api.resolv.chat/api/contacts/alltickets |
| Ticket | API Obter Protocolos de um Ticket | Todas | POST | https://api.resolv.chat/api/tickets/getproto |
| Ticket | API Atualizar Ticket | Todas | POST | https://api.resolv.chat/api/tickets/updateAPI |
| Ticket | API Atualizar Tags | Todas | POST | https://api.resolv.chat/api/tags/add |
| Ticket | API Encerrar Ticket | Todas | POST | https://api.resolv.chat/api/messages/finish |
| Ticket | API Encerrar Ticket em Massa | Todas | POST | https://api.resolv.chat/api/tickets/closestatus |
| Ticket | API Encerrar Tickets por "Dias de Inatividade" | Todas | POST | https://api.resolv.chat/api/tickets/closeforced, https://api.resolv.chat/api/tickets/closeforcedAll |
| Ticket | API Transferir Tickets para uma Fila | Todas | POST | https://api.resolv.chat/api/tickets/changequeue |
| Ticket | API Transferir Tickets entre Conexões | Todas | POST | https://api.resolv.chat/api/tickets/changeconnection |

## * Conteúdos sobre APIs

### * Conteúdos sobre APIs

- URL helper: `https://help.resolv.chat/principal/apis/conteudos-sobre-apis/`
- Breadcrumb: `Principal > APIs > * Conteúdos sobre APIs`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

### Mapa de API

- URL helper: `https://help.resolv.chat/principal/apis/conteudos-sobre-apis/mapa-de-api/`
- Breadcrumb: `Principal > APIs > * Conteúdos sobre APIs > Mapa de API`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

#### Notas do artigo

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

### API x Webhook

- URL helper: `https://help.resolv.chat/principal/apis/conteudos-sobre-apis/api-x-webhook/`
- Breadcrumb: `Principal > APIs > * Conteúdos sobre APIs > API x Webhook`
- API/tipo: `não informado`
- Método(s): `POST`
- Campos detectados: `não detectado`

#### Notas do artigo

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

### Estrutura de API

- URL helper: `https://help.resolv.chat/principal/apis/conteudos-sobre-apis/estrutura-de-api/`
- Breadcrumb: `Principal > APIs > * Conteúdos sobre APIs > Estrutura de API`
- API/tipo: `não informado`
- Método(s): `GET, POST, PUT, DELETE`
- Path(s):
  - `/api/messages/send`
  - `/api/whatsapp-status`
- Campos detectados: `body, casado, chave, filhos, idade, nome, nomes, number, openTicket, pessoa, queueId`

#### Retorno / resposta observada

```text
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
```

#### Notas do artigo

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

### Bibliotecas

- URL helper: `https://help.resolv.chat/principal/apis/conteudos-sobre-apis/bibliotecas/`
- Breadcrumb: `Principal > APIs > * Conteúdos sobre APIs > Bibliotecas`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

#### Notas do artigo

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

### Retornos de API

- URL helper: `https://help.resolv.chat/principal/apis/conteudos-sobre-apis/retornos-de-api/`
- Breadcrumb: `Principal > APIs > * Conteúdos sobre APIs > Retornos de API`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

#### Notas do artigo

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

## * Pré-Requisitos APIs

### * Pré-Requisitos APIs

- URL helper: `https://help.resolv.chat/principal/apis/pre-requisitos-apis/`
- Breadcrumb: `Principal > APIs > * Pré-Requisitos APIs`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

#### Notas do artigo

Pré-requisitos API
Definir um Token na Conexão ( tutorial aqui )
Ativar API Externa em
Configurações Planos
*
* Solicitar a ativação com nossa equipe da Resolv Chat.
Entre em contato com nosso Suporte.

## API WhatsMeow v1 – Depreciada

### API WhatsMeow v1 – Depreciada

- URL helper: `https://help.resolv.chat/principal/apis/api-whatsmeow/`
- Breadcrumb: `Principal > APIs > API WhatsMeow v1 – Depreciada`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

### API Mensagem de Texto

- URL helper: `https://help.resolv.chat/principal/apis/api-whatsmeow/api-mensagem-de-texto/`
- Breadcrumb: `Principal > APIs > API WhatsMeow v1 – Depreciada > API Mensagem de Texto`
- API/tipo: `WhatsMeow`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendText`
- Path(s):
  - `/api/messages/whatsmeow/sendText`
- Campos detectados: `Details, Id, Timestamp, body, code, data, mensagem, number, retorno, success`

#### Retorno / resposta observada

```text
Retorno de API (Payload de Resposta)
Exemplo de retorno do envio de mensagem:
[
{
"mensagem": "Mensagem de TEXTO via WHATSMEOW enviada SEM TICKET",
"retorno": {
"code": 200,
"data": {
"Details": "Sent",
"Id": "34EB02732CE84942E4C7",
"Timestamp": "2025-03-06T15:56:37-03:00"
},
"success": true
}
]
```

#### Notas do artigo

API: WhatsMeow
Envia uma mensagem de texto.
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint POST
https://api.resolv.chat/api/messages/whatsmeow/sendText
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendText',
"number": "5511999999999",
"body": "Olá, tudo bem?"
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
Retorno de API (Payload de Resposta)
Exemplo de retorno do envio de mensagem:
[
{
"mensagem": "Mensagem de TEXTO via WHATSMEOW enviada SEM TICKET",
"retorno": {
"code": 200,
"data": {

### API Enviar Imagem Base64

- URL helper: `https://help.resolv.chat/principal/apis/api-whatsmeow/api-enviar-imagem-base64/`
- Breadcrumb: `Principal > APIs > API WhatsMeow v1 – Depreciada > API Enviar Imagem Base64`
- API/tipo: `WhatsMeow`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendImage64`
- Path(s):
  - `/api/messages/whatsmeow/sendImage64`
- Campos detectados: `body, caption, number`

#### Notas do artigo

API: WhatsMeow
Envia uma imagem em formato base64.
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint POST
https://api.resolv.chat/api/messages/whatsmeow/sendImage64
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendImage64',
"number": "5511999999999",
"body": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAABHNCSVQICAgIfAhkiAAAAAlwSFlzAAAApgAAAKYB3X3/OAAAABl0RVh0U29mdHdhcmUAd3d3Lmlua3NjYXBlLm9yZ5vuPBoAAANCSURBVEiJtZZPbBtFFMZ/M7ubXdtdb1xSFyeilBapySVU8h8OoFaooFSqiihIVIpQBKci6KEg9Q6H9kovIHoCIVQJJCKE1ENFjnAgcaSGC6rEnxBwA04Tx43t2FnvDAfjkNibxgHxnWb2e/u992bee7tCa00YFsffekFY+nUzFtjW0LrvjRXrCDIAaPLlW0nHL0SsZtVoaF98mLrx3pdhOqLtYPHChahZcYYO7KvPFxvRl5XPp1sN3adWiD1ZAqD6XYK1b/dvE5IWryTt2udLFedwc1+9kLp+vbbpoDh+6TklxBeAi9TL0taeWpdmZzQDry0AcO+jQ12RyohqqoYoo8RDwJrU+qXkjWtfi8Xxt58BdQuwQs9qC/afLwCw8tnQbqYAPsgxE1S6F3EAIXux2oQFKm0ihMsOF71dHYx+f3NND68ghCu1YIoePPQN1pGRABkJ6Bus96CutRZMydTl+TvuiRW1m3n0eDl0vRPcEysqdXn+jsQPsrHMquGeXEaY4Yk4wxWcY5V/9scqOMOVUFthatyTy8QyqwZ+kDURKoMWxNKr2EeqVKcTNOajqKoBgOE28U4tdQl5p5bwCw7BWquaZSzAPlwjlithJtp3pTImSqQRrb2Z8PHGigD4RZuNX6JYj6wj7O4TFLbCO/Mn/m8R+h6rYSUb3ekokRY6f/YukArN979jcW+V/S8g0eT/N3VN3kTqWbQ428m9/8k0P/1aIhF36PccEl6EhOcAUCrXKZXXWS3XKd2vc/TRBG9O5ELC17MmWubD2nKhUKZa26Ba2+D3P+4/MNCFwg59oWVeYhkzgN/JDR8deKBoD7Y+ljEjGZ0sosXVTvbc6RHirr2reNy1OXd6pJsQ+gqjk8VWFYmHrwBzW/n+uMPFiRwHB2I7ih8ciHFxIkd/3Omk5tCDV1t+2nNu5sxxpDFNx+huNhVT3/zMDz8usXC3ddaHBj1GHj/As08fwTS7Kt1HBTmyN29vdwAw+/wbwLVOJ3uAD1wi/dUH7Qei66PfyuRj4Ik9is+hglfbkbfR3cnZm7chlUWLdwmprtCohX4HUtlOcQjLYCu+fzGJH2QRKvP3UNz8bWk1qMxjGTOMThZ3kvgLI5AzFfo379UAAAAASUVORK5CYII=",
"caption": "Caption"
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

### API Enviar Áudio Base64

- URL helper: `https://help.resolv.chat/principal/apis/api-whatsmeow/api-enviar-audio-base64/`
- Breadcrumb: `Principal > APIs > API WhatsMeow v1 – Depreciada > API Enviar Áudio Base64`
- API/tipo: `WhatsMeow`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendAudio64`
- Path(s):
  - `/api/messages/whatsmeow/sendAudio64`
- Campos detectados: `body, number`

#### Notas do artigo

API: WhatsMeow
Envia um áudio em formato base64.
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint POST
https://api.resolv.chat/api/messages/whatsmeow/sendAudio64
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendAudio64',
"number": "5511999999999",
"body": "data:audio/ogg;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAABHNCSVQICAgIfAhkiAAAAAlwSFlzAAAApgAAAKYB3X3/OAAAABl0RVh0U29mdHdhcmUAd3d3Lmlua3NjYXBlLm9yZ5vuPBoAAANCSURBVEiJtZZPbBtFFMZ/M7ubXdtdb1xSFyeilBapySVU8h8OoFaooFSqiihIVIpQBKci6KEg9Q6H9kovIHoCIVQJJCKE1ENFjnAgcaSGC6rEnxBwA04Tx43t2FnvDAfjkNibxgHxnWb2e/u992bee7tCa00YFsffekFY+nUzFtjW0LrvjRXrCDIAaPLlW0nHL0SsZtVoaF98mLrx3pdhOqLtYPHChahZcYYO7KvPFxvRl5XPp1sN3adWiD1ZAqD6XYK1b/dvE5IWryTt2udLFedwc1+9kLp+vbbpoDh+6TklxBeAi9TL0taeWpdmZzQDry0AcO+jQ12RyohqqoYoo8RDwJrU+qXkjWtfi8Xxt58BdQuwQs9qC/afLwCw8tnQbqYAPsgxE1S6F3EAIXux2oQFKm0ihMsOF71dHYx+f3NND68ghCu1YIoePPQN1pGRABkJ6Bus96CutRZMydTl+TvuiRW1m3n0eDl0vRPcEysqdXn+jsQPsrHMquGeXEaY4Yk4wxWcY5V/9scqOMOVUFthatyTy8QyqwZ+kDURKoMWxNKr2EeqVKcTNOajqKoBgOE28U4tdQl5p5bwCw7BWquaZSzAPlwjlithJtp3pTImSqQRrb2Z8PHGigD4RZuNX6JYj6wj7O4TFLbCO/Mn/m8R+h6rYSUb3ekokRY6f/YukArN979jcW+V/S8g0eT/N3VN3kTqWbQ428m9/8k0P/1aIhF36PccEl6EhOcAUCrXKZXXWS3XKd2vc/TRBG9O5ELC17MmWubD2nKhUKZa26Ba2+D3P+4/MNCFwg59oWVeYhkzgN/JDR8deKBoD7Y+ljEjGZ0sosXVTvbc6RHirr2reNy1OXd6pJsQ+gqjk8VWFYmHrwBzW/n+uMPFiRwHB2I7ih8ciHFxIkd/3Omk5tCDV1t+2nNu5sxxpDFNx+huNhVT3/zMDz8usXC3ddaHBj1GHj/As08fwTS7Kt1HBTmyN29vdwAw+/wbwLVOJ3uAD1wi/dUH7Qei66PfyuRj4Ik9is+hglfbkbfR3cnZm7chlUWLdwmprtCohX4HUtlOcQjLYCu+fzGJH2QRKvP3UNz8bWk1qMxjGTOMThZ3kvgLI5AzFfo379UAAAAASUVORK5CYII="
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## Botões no WhatsApp

### Botões no WhatsApp

- URL helper: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

#### Notas do artigo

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

### * Pré-Requisitos Botões

- URL helper: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/pre-requisitos-botoes/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > * Pré-Requisitos Botões`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

#### Notas do artigo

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

### API Botão Carrossel

- URL helper: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/api-botao-carrossel/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão Carrossel`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendCarousel`
- Path(s):
  - `/api/messages/whatsmeow/sendCarousel`
- Campos detectados: `body, buttons, cards, footer, id, imageUrl, number, openTicket, queueId, text, title`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números)
- ➡️ “openTicket”:
- ➡️ “cards”: array de cards

#### Notas do artigo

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

### API Botão Copia e Cola

- URL helper: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/botao-copia-e-cola-api/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão Copia e Cola`
- API/tipo: `Baileys`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendCopyPaste`
- Path(s):
  - `/api/messages/sendCopyPaste`
- Campos detectados: `body, customData, name, number, params`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números)
- ➡️ “body”: texto antes do botão
- ➡️ “name”: cta_copy
- ➡️ “params”:

#### Retorno / resposta observada

```text
Retorno de API (Payload de Resposta)
Exemplo de retorno do envio de botão Copia e Cola:
{
"mensagem": "Mensagem enviada SEM TICKET",
"ticket": null
}
```

#### Notas do artigo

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

### API Botão Copia e Cola

- URL helper: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/api-botao-copia-e-cola-pro/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão Copia e Cola`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendButtonsPRO`
- Campos detectados: `body, buttons, code, footer, openTicket, phone, text, title, type`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “openTicket”:
- ➡️ “phone”: telefone do destinatário no formato ddi ddd numero (somente números)
- ➡️ “title”: texto do título
- ➡️ “body”: texto principal
- ➡️ “footer”: texto do rodapé
- ➡️ “buttons”:

#### Notas do artigo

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

### API Botão URL

- URL helper: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/botao-url-api/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão URL`
- API/tipo: `Baileys`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendURLBTN`
- Path(s):
  - `/api/messages/sendURLBTN`
- Campos detectados: `body, customData, name, number, params`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números)
- ➡️ “body”: texto antes do botão
- ➡️ “name”: cta_url
- ➡️ “params”:

#### Retorno / resposta observada

```text
Retorno de API (Payload de Resposta)
Exemplo de retorno do envio de botão URL:
{
"mensagem": "Mensagem enviada SEM TICKET",
"ticket": null
}
```

#### Notas do artigo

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

### API Botão URL

- URL helper: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/api-botao-url-pro/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão URL`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendButtonsPRO`
- Campos detectados: `body, buttons, footer, openTicket, phone, text, title, type, url`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “openTicket”:
- ➡️ “phone”: telefone do destinatário no formato ddi ddd numero (somente números)
- ➡️ “title”: texto do título
- ➡️ “body”: texto principal
- ➡️ “footer”: texto do rodapé
- ➡️ “buttons”:

#### Notas do artigo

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

### API Oficial Botão URL

- URL helper: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/api-oficial-botao-url/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Oficial Botão URL`
- API/tipo: `Oficial`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendCTAURL`
- Path(s):
  - `/api/messages/sendCTAURL`
- Campos detectados: `body, displayText, footer, header, number, text, type, url`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “ number “: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “ type “: button
- ➡️ “ header ” (opcional): pode ser text
- ➡️ “ body “:
- ➡️ “ footer “:
- ➡️ “ displayText “: texto do botão.
- ➡️ “ url “: url do botão.

#### Notas do artigo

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

### API Botão Quick Reply

- URL helper: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/botao-quick-reply-api/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão Quick Reply`
- API/tipo: `Baileys`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendBTN2`
- Path(s):
  - `/api/messages/sendBTN2`
- Campos detectados: `body, customData, name, nameb, number, params, paramsb`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números)
- ➡️ “body”: texto antes do botões
- ➡️ “name”: quick_reply
- ➡️ “params”:
- ➡️ “nameb”: quick_reply
- ➡️ “paramsb”:

#### Retorno / resposta observada

```text
Retorno de API (Payload de Resposta)
Exemplo de retorno do envio de botão quick reply:
{
"mensagem": "Mensagem enviada SEM TICKET",
"ticket": null
}
```

#### Notas do artigo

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

### API Botão Quick Reply

- URL helper: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/api-botao-quick-reply-pro/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão Quick Reply`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendButtonsPRO`
- Campos detectados: `body, buttons, footer, id, openTicket, phone, text, title, type`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “openTicket”:
- ➡️ “phone”: telefone do destinatário no formato ddi ddd numero (somente números)
- ➡️ “title”: texto do título
- ➡️ “body”: texto principal
- ➡️ “footer”: texto do rodapé
- ➡️ “buttons”:

#### Notas do artigo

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

### API Oficial Botão Quick Reply

- URL helper: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/api-oficial-botao-quick-reply/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Oficial Botão Quick Reply`
- API/tipo: `Oficial`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendInteractive`
- Path(s):
  - `/api/messages/sendInteractive`
- Campos detectados: `body, buttons, document, filename, footer, header, id, link, number, reply, text, title, type`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “ number “: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “ type “: button
- ➡️ “ header ” (opcional): pode ser text
- ➡️ “ body “:
- ➡️ “ footer “:
- ➡️ “ buttons “:

#### Notas do artigo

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

### API Botão Ligação

- URL helper: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/api-botao-ligacao-pro/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão Ligação`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendButtonsPRO`
- Campos detectados: `body, buttons, footer, openTicket, phone, phoneNumber, text, title, type`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “openTicket”:
- ➡️ “phone”: telefone do destinatário no formato ddi ddd numero (somente números)
- ➡️ “title”: texto do título
- ➡️ “body”: texto principal
- ➡️ “footer”: texto do rodapé
- ➡️ “buttons”:

#### Notas do artigo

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

### API Botão Pix

- URL helper: `https://help.resolv.chat/principal/apis/botoes-no-whatsapp/api-botao-pix-pro/`
- Breadcrumb: `Principal > APIs > Botões no WhatsApp > API Botão Pix`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendButtonsPRO`
- Campos detectados: `body, buttons, footer, openTicket, phone, pixKey, pixType, text, title, type`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “openTicket”:
- ➡️ “phone”: telefone do destinatário no formato ddi ddd numero (somente números)
- ➡️ “title”: texto do título
- ➡️ “body”: texto principal
- ➡️ “footer”: texto do rodapé
- ➡️ “buttons”:

#### Notas do artigo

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

## CRM

### CRM

- URL helper: `https://help.resolv.chat/principal/apis/crm/`
- Breadcrumb: `Principal > APIs > CRM`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

### API Criar Oportunidade

- URL helper: `https://help.resolv.chat/principal/apis/crm/api-criar-oportunidade/`
- Breadcrumb: `Principal > APIs > CRM > API Criar Oportunidade`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/oportunidade`
- Path(s):
  - `/api/oportunidade`
- Campos detectados: `contactId, etapadofunil, free1, free2, free3, free4, message, name, produto, tagIds, ticketId, userId, valor`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “contactId”: ID do contato na plataforma.
- ➡️ “userId”: ID do atendente.
- ➡️ “name”: Nome da Oportunidade.
- ➡️ “message”: Informações adicionais sobre a oportunidade.
- ➡️ “etapadofunil”: Nome da Etapa do Funil.
- ➡️ “produto”: Nome do Produto.
- ➡️ “valor”: Valor no formato decimal (onde os centavos são representados após o “ponto”).
- ➡️ “free1”: Informações do Campo Livre 1.
- ➡️ “free2”: Informações do Campo Livre 2.
- ➡️ “free3”: Informações do Campo Livre 3.
- ➡️ “free4”: Informações do Campo Livre 4.
- ➡️ “tagsIds”: Array de ID de tags de CRM.

#### Notas do artigo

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

### API Atualizar Oportunidade

- URL helper: `https://help.resolv.chat/principal/apis/crm/api-atualizar-oportunidade/`
- Breadcrumb: `Principal > APIs > CRM > API Atualizar Oportunidade`
- API/tipo: `Todas`
- Método(s): `PUT`
- URL(s):
  - `https://api.resolv.chat/api/oportunidade`
- Path(s):
  - `/api/oportunidade`
- Campos detectados: `etapadofunil, free1, free2, free3, free4, id, message, name, produto, tagIds, valor`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “id”: ID da oportunidade a ser atualizada.
- ➡️ “name”: Nome da Oportunidade.
- ➡️ “message”: Informações adicionais sobre a oportunidade.
- ➡️ “etapadofunil”: Nome da Etapa do Funil.
- ➡️ “produto”: Nome do Produto.
- ➡️ “valor”: Valor no formato decimal (onde os centavos são representados após o “ponto”).
- ➡️ “free1”: Informações do Campo Livre 1.
- ➡️ “free2”: Informações do Campo Livre 2.
- ➡️ “free3”: Informações do Campo Livre 3.
- ➡️ “free4”: Informações do Campo Livre 4.
- ➡️ “tagsIds”: Array de ID de tags de CRM.

#### Notas do artigo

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

### API Deletar Oportunidade

- URL helper: `https://help.resolv.chat/principal/apis/crm/api-deletar-oportunidade/`
- Breadcrumb: `Principal > APIs > CRM > API Deletar Oportunidade`
- API/tipo: `Todas`
- Método(s): `DELETE`
- URL(s):
  - `https://api.resolv.chat/api/oportunidade`
- Path(s):
  - `/api/oportunidade`
- Campos detectados: `id`

#### Payload / parâmetros

```json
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
```

#### Notas do artigo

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
"id": 147
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

### API Criar Produto

- URL helper: `https://help.resolv.chat/principal/apis/crm/api-criar-produto/`
- Breadcrumb: `Principal > APIs > CRM > API Criar Produto`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/products/`
- Path(s):
  - `/api/products/`
- Campos detectados: `description, details, imageUrl, name, price`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “name”: Nome do produto. Obrigatório.
- ➡️ “price”: Preço do produto em formato decimal. (onde os centavos são representados após o “ponto”). Ex: 1500.00 . Obrigatório.
- ➡️ “description”: Descrição curta do produto.
- ➡️ “details”: Detalhes completos ou especificações do produto.
- ➡️ “imageUrl”: URL da imagem do produto.

#### Notas do artigo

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
"name": "Consultoria Premium",
"price": 1500.00,

### API Obter Produtos

- URL helper: `https://help.resolv.chat/principal/apis/crm/api-obter-produtos/`
- Breadcrumb: `Principal > APIs > CRM > API Obter Produtos`
- API/tipo: `Todas`
- Método(s): `GET`
- URL(s):
  - `https://api.resolv.chat/products/list`
- Campos detectados: `não detectado`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ sem payload

#### Notas do artigo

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
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

### API Obter Produto por ID

- URL helper: `https://help.resolv.chat/principal/apis/crm/api-obter-produto-por-id/`
- Breadcrumb: `Principal > APIs > CRM > API Obter Produto por ID`
- API/tipo: `Todas`
- Método(s): `GET`
- URL(s):
  - `https://api.resolv.chat/products/details`
- Campos detectados: `id`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “ id”: ID do produto a ser consultado.

#### Notas do artigo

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
"id": 7
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

### API Atualizar Produto

- URL helper: `https://help.resolv.chat/principal/apis/crm/api-atualizar-produto/`
- Breadcrumb: `Principal > APIs > CRM > API Atualizar Produto`
- API/tipo: `Todas`
- Método(s): `PUT`
- URL(s):
  - `https://api.resolv.chat/api/products`
- Path(s):
  - `/api/products`
- Campos detectados: `description, details, id, imageUrl, name, price`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “id”: ID do produto a ser atualizado.
- ➡️ “name”: Novo nome do produto.
- ➡️ “price”: Novo preço em formato decimal (onde os centavos são representados após o “ponto”). Ex: 1800.00 .
- ➡️ “description”: Nova descrição curta do produto.
- ➡️ “details”: Novos detalhes ou especificações do produto.
- ➡️ “imageUrl”: Nova URL da imagem do produto.

#### Notas do artigo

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

### API Deletar Produto

- URL helper: `https://help.resolv.chat/principal/apis/crm/api-deletar-produto/`
- Breadcrumb: `Principal > APIs > CRM > API Deletar Produto`
- API/tipo: `Todas`
- Método(s): `DELETE`
- URL(s):
  - `https://api.resolv.chat/api/products`
- Path(s):
  - `/api/products`
- Campos detectados: `id`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “id”: ID do produto a ser removido.

#### Notas do artigo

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
"id": 31
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);

## Conexões

### Conexões

- URL helper: `https://help.resolv.chat/principal/apis/conexoes/`
- Breadcrumb: `Principal > APIs > Conexões`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

### API Criar Conexão

- URL helper: `https://help.resolv.chat/principal/apis/conexoes/api-criar-conexao/`
- Breadcrumb: `Principal > APIs > Conexões > API Criar Conexão`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/nova-conexao`
- Path(s):
  - `/api/nova-conexao`
- Campos detectados: `isDefault, name, token, webhook`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “name”: nome da conexão.
- ➡️ “isDefault”: definir se é uma conexão padrão. true
- ➡️ “token”: defina um token ou deixe “”
- ➡️ “webhook”: null

#### Notas do artigo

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
"name": "principal",
"isDefault": false,

### API Obter QR Code

- URL helper: `https://help.resolv.chat/principal/apis/conexoes/api-obter-qr-code/`
- Breadcrumb: `Principal > APIs > Conexões > API Obter QR Code`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/whatsappqrcodepro`
- Path(s):
  - `/api/whatsappqrcodepro`
- Campos detectados: `não detectado`

#### Payload / parâmetros

```json
// sem payload
➡️ sem payload
```

#### Descrição de campos observada

- ➡️ sem payload

#### Retorno / resposta observada

```text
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
```

#### Notas do artigo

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
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
FLOWBUILDER

### API Status das Conexões

- URL helper: `https://help.resolv.chat/principal/apis/conexoes/api-status-das-conexoes/`
- Breadcrumb: `Principal > APIs > Conexões > API Status das Conexões`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/whatsapp-status`
- Path(s):
  - `/api/whatsapp-status`
- Campos detectados: `WhatsappQueue, battery, channel, closeMessage, color, companyId, complationMessage, coverImage, createdAt, excluded, excludedwpw, farewellMessage, greetingMessage, hubtoken, id, ignoreNumbers, importmessages, inatividade, inatividadeNQ, isDefault, ixcrandom, markasread, name, number, outOfHoursMessage, plugged, provider, qrcode, queueId, queues, ratingMessage, removido, retries, selectedCommentQueueId, selectedInterval, selectedMoveQueueId, status, token, updatedAt, webhook, whatsappId, whatsapps, whatsmeowid, whatsmeowname, whatsmeowtoken, whatsmeowurl, whavoip_token`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ sem payload

#### Retorno / resposta observada

```text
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
```

#### Notas do artigo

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

### API Reiniciar Conexões

- URL helper: `https://help.resolv.chat/principal/apis/conexoes/api-reiniciar-conexoes/`
- Breadcrumb: `Principal > APIs > Conexões > API Reiniciar Conexões`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/whatsapp-restart`
  - `https://api.resolv.chat/api/whatsapp-restart/`
- Path(s):
  - `/api/whatsapp-restart`
  - `/api/whatsapp-restart/`
- Campos detectados: `não detectado`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ sem payload

#### Notas do artigo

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
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## Contatos

### Contatos

- URL helper: `https://help.resolv.chat/principal/apis/contatos/`
- Breadcrumb: `Principal > APIs > Contatos`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

### API Criar Contato

- URL helper: `https://help.resolv.chat/principal/apis/contatos/api-criar-contato/`
- Breadcrumb: `Principal > APIs > Contatos > API Criar Contato`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/contacts`
- Path(s):
  - `/api/contacts`
- Campos detectados: `aniversario, carteiraId, cidade, cpfcnpj, email, endereco, estado, extraInfo, genero, name, number, referencia, value`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “dados gerais”: os campos são auto explicativos, de formatação livre
- ➡️ “referencia”: quem indicou o contato
- ➡️ “aniversário”: data de nascimento no formato
- ➡️ “carteiraId”: ID do atendente da carteira (caso habilitado)

#### Notas do artigo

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

### API Criar Contato (com validação)

- URL helper: `https://help.resolv.chat/principal/apis/contatos/api-criar-contato-com-validacao/`
- Breadcrumb: `Principal > APIs > Contatos > API Criar Contato (com validação)`
- API/tipo: `Básica, Pro`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/contactswv`
- Path(s):
  - `/api/contactswv`
- Campos detectados: `aniversario, carteiraId, cidade, cpfcnpj, email, endereco, estado, extraInfo, genero, name, number, referencia, value`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “dados gerais”: os campos são auto explicativos, de formatação livre
- ➡️ “referencia”: quem indicou o contato
- ➡️ “aniversário”: data de nascimento no formato
- ➡️ “carteiraId”: ID do atendente da carteira (caso habilitado)

#### Notas do artigo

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

### API Validar Contato

- URL helper: `https://help.resolv.chat/principal/apis/contatos/api-validar-contato/`
- Breadcrumb: `Principal > APIs > Contatos > API Validar Contato`
- API/tipo: `Básica, Pro`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/isValid`
- Path(s):
  - `/api/isValid`
- Campos detectados: `number`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).

#### Notas do artigo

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
"number": "5511956622626"
}',
'Content-Type: application/json',

### Obter um Contato

- URL helper: `https://help.resolv.chat/principal/apis/contatos/obter-um-contato/`
- Breadcrumb: `Principal > APIs > Contatos > Obter um Contato`
- API/tipo: `Todas`
- Método(s): `GET`
- URL(s):
  - `https://api.resolv.chat/api/contacts/single`
- Path(s):
  - `/api/contacts/single`
- Campos detectados: `number`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).

#### Notas do artigo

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
"number": "5511956622626"
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

### API Obter Contatos

- URL helper: `https://help.resolv.chat/principal/apis/contatos/api-obter-contatos/`
- Breadcrumb: `Principal > APIs > Contatos > API Obter Contatos`
- API/tipo: `Todas`
- Método(s): `GET`
- URL(s):
  - `https://api.resolv.chat/api/contacts/all`
- Path(s):
  - `/api/contacts/all`
- Campos detectados: `não detectado`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ sem payload

#### Notas do artigo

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
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

### API Obter Contatos por Tag

- URL helper: `https://help.resolv.chat/principal/apis/contatos/api-obter-contatos-por-tag/`
- Breadcrumb: `Principal > APIs > Contatos > API Obter Contatos por Tag`
- API/tipo: `Todas`
- Método(s): `GET`
- URL(s):
  - `https://api.resolv.chat/api/contacts/findbytag`
- Path(s):
  - `/api/contacts/findbytag`
- Campos detectados: `tagid`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “tagid”: ID da tag

#### Notas do artigo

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
"tagid":"56"
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);

### API Atualizar Contato

- URL helper: `https://help.resolv.chat/principal/apis/contatos/api-atualizar-contato/`
- Breadcrumb: `Principal > APIs > Contatos > API Atualizar Contato`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/contact/update`
- Path(s):
  - `/api/contact/update`
- Campos detectados: `aniversario, carteiraId, cidade, cpfcnpj, email, endereco, estado, extraInfo, genero, id, name, number, referencia, value`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “id”: ID do contato cadastrado na plataforma
- ➡️ “dados gerais”: os campos são auto explicativos, de formatação livre
- ➡️ “referencia”: quem indicou o contato
- ➡️ “aniversário”: data de nascimento no formato
- ➡️ “carteiraId”: ID do atendente da carteira (caso habilitado)

#### Notas do artigo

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

### API Deletar TODOS os Contatos

- URL helper: `https://help.resolv.chat/principal/apis/contatos/api-deletar-todos-os-contatos/`
- Breadcrumb: `Principal > APIs > Contatos > API Deletar TODOS os Contatos`
- API/tipo: `Todas`
- Método(s): `DELETE`
- URL(s):
  - `https://api.resolv.chat/contacts-delete`
- Campos detectados: `não detectado`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ sem payload: repita a chamada da API quantas vezes forem necessárias até apagar todos os contatos.

#### Notas do artigo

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
'Authorization: {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## Equipe

### Equipe

- URL helper: `https://help.resolv.chat/principal/apis/equipe/`
- Breadcrumb: `Principal > APIs > Equipe`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

### API Obter Usuários da Empresa

- URL helper: `https://help.resolv.chat/principal/apis/equipe/api-obter-usuarios-da-empresa/`
- Breadcrumb: `Principal > APIs > Equipe > API Obter Usuários da Empresa`
- API/tipo: `Todas`
- Método(s): `GET`
- URL(s):
  - `https://api.resolv.chat/api/company/users`
- Path(s):
  - `/api/company/users`
- Campos detectados: `não detectado`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ sem payload

#### Notas do artigo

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
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

### API Transferir Carteira de Clientes

- URL helper: `https://help.resolv.chat/principal/apis/equipe/api-transferir-carteira-de-clientes/`
- Breadcrumb: `Principal > APIs > Equipe > API Transferir Carteira de Clientes`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/contacts/changecarteira`
- Path(s):
  - `/api/contacts/changecarteira`
- Campos detectados: `NEW_carteiraId, OLD_carteiraId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “OLD_carteiraId”: ID do User da Equipe que irá transferir sua carteira.
- ➡️ “NEW_carteiraId”: ID do User da Equipe que recebe a transferência da carteira.

#### Notas do artigo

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
"OLD_carteiraId":39,
"NEW_carteiraId":40
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));

## Extras

### Extras

- URL helper: `https://help.resolv.chat/principal/apis/extras/`
- Breadcrumb: `Principal > APIs > Extras`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

### API Enviar Status de Texto

- URL helper: `https://help.resolv.chat/principal/apis/extras/api-enviar-status-de-texto/`
- Breadcrumb: `Principal > APIs > Extras > API Enviar Status de Texto`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendTextStatus`
- Path(s):
  - `/api/messages/whatsmeow/sendTextStatus`
- Campos detectados: `backgroundcolor, body, color, font`

#### Payload / parâmetros

```json
{
"body": "Testando",
"color": 4294967295,
"backgroundcolor": 4285408638,
"font": 10
}
➡️ “body”: Mensagem de texto.
➡️ “color”: Cor do texto.
➡️ “backgroundcolor”: Cor do fundo.
➡️ “font”: Tamanho da fonte.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendTextStatus',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"body": "Testando",
"color": 4294967295,
"backgroundcolor": 4285408638,
"font": 10
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
```

#### Descrição de campos observada

- ➡️ “body”: Mensagem de texto.
- ➡️ “color”: Cor do texto.
- ➡️ “backgroundcolor”: Cor do fundo.
- ➡️ “font”: Tamanho da fonte.

#### Notas do artigo

🧩 Enviar status de texto.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendTextStatus
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"body": "Testando",
"color": 4294967295,
"backgroundcolor": 4285408638,
"font": 10
}
➡️ “body”: Mensagem de texto.
➡️ “color”: Cor do texto.
➡️ “backgroundcolor”: Cor do fundo.
➡️ “font”: Tamanho da fonte.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendTextStatus',
"body": "Testando",
"color": 4294967295,
"backgroundcolor": 4285408638,
"font": 10

### API Enviar Status de Imagem

- URL helper: `https://help.resolv.chat/principal/apis/extras/api-enviar-status-de-imagem/`
- Breadcrumb: `Principal > APIs > Extras > API Enviar Status de Imagem`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendImageStatus`
- Path(s):
  - `/api/messages/whatsmeow/sendImageStatus`
- Campos detectados: `body, caption`

#### Payload / parâmetros

```json
{
"body": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAABHNCSVQICAgIfAhkiAAAAAlwSFlzAAAApgAAAKYB3X3/OAAAABl0RVh0U29mdHdhcmUAd3d3Lmlua3NjYXBlLm9yZ5vuPBoAAANCSURBVEiJtZZPbBtFFMZ/M7ubXdtdb1xSFyeilBapySVU8h8OoFaooFSqiihIVIpQBKci6KEg9Q6H9kovIHoCIVQJJCKE1ENFjnAgcaSGC6rEnxBwA04Tx43t2FnvDAfjkNibxgHxnWb2e/u992bee7tCa00YFsffekFY+nUzFtjW0LrvjRXrCDIAaPLlW0nHL0SsZtVoaF98mLrx3pdhOqLtYPHChahZcYYO7KvPFxvRl5XPp1sN3adWiD1ZAqD6XYK1b/dvE5IWryTt2udLFedwc1+9kLp+vbbpoDh+6TklxBeAi9TL0taeWpdmZzQDry0AcO+jQ12RyohqqoYoo8RDwJrU+qXkjWtfi8Xxt58BdQuwQs9qC/afLwCw8tnQbqYAPsgxE1S6F3EAIXux2oQFKm0ihMsOF71dHYx+f3NND68ghCu1YIoePPQN1pGRABkJ6Bus96CutRZMydTl+TvuiRW1m3n0eDl0vRPcEysqdXn+jsQPsrHMquGeXEaY4Yk4wxWcY5V/9scqOMOVUFthatyTy8QyqwZ+kDURKoMWxNKr2EeqVKcTNOajqKoBgOE28U4tdQl5p5bwCw7BWquaZSzAPlwjlithJtp3pTImSqQRrb2Z8PHGigD4RZuNX6JYj6wj7O4TFLbCO/Mn/m8R+h6rYSUb3ekokRY6f/YukArN979jcW+V/S8g0eT/N3VN3kTqWbQ428m9/8k0P/1aIhF36PccEl6EhOcAUCrXKZXXWS3XKd2vc/TRBG9O5ELC17MmWubD2nKhUKZa26Ba2+D3P+4/MNCFwg59oWVeYhkzgN/JDR8deKBoD7Y+ljEjGZ0sosXVTvbc6RHirr2reNy1OXd6pJsQ+gqjk8VWFYmHrwBzW/n+uMPFiRwHB2I7ih8ciHFxIkd/3Omk5tCDV1t+2nNu5sxxpDFNx+huNhVT3/zMDz8usXC3ddaHBj1GHj/As08fwTS7Kt1HBTmyN29vdwAw+/wbwLVOJ3uAD1wi/dUH7Qei66PfyuRj4Ik9is+hglfbkbfR3cnZm7chlUWLdwmprtCohX4HUtlOcQjLYCu+fzGJH2QRKvP3UNz8bWk1qMxjGTOMThZ3kvgLI5AzFfo379UAAAAASUVORK5CYII=",
"caption": "Teste"
}
➡️ “body”: Imagem em base64.
➡️ “caption”: Legenda.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendImageStatus',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"body": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAABHNCSVQICAgIfAhkiAAAAAlwSFlzAAAApgAAAKYB3X3/OAAAABl0RVh0U29mdHdhcmUAd3d3Lmlua3NjYXBlLm9yZ5vuPBoAAANCSURBVEiJtZZPbBtFFMZ/M7ubXdtdb1xSFyeilBapySVU8h8OoFaooFSqiihIVIpQBKci6KEg9Q6H9kovIHoCIVQJJCKE1ENFjnAgcaSGC6rEnxBwA04Tx43t2FnvDAfjkNibxgHxnWb2e/u992bee7tCa00YFsffekFY+nUzFtjW0LrvjRXrCDIAaPLlW0nHL0SsZtVoaF98mLrx3pdhOqLtYPHChahZcYYO7KvPFxvRl5XPp1sN3adWiD1ZAqD6XYK1b/dvE5IWryTt2udLFedwc1+9kLp+vbbpoDh+6TklxBeAi9TL0taeWpdmZzQDry0AcO+jQ12RyohqqoYoo8RDwJrU+qXkjWtfi8Xxt58BdQuwQs9qC/afLwCw8tnQbqYAPsgxE1S6F3EAIXux2oQFKm0ihMsOF71dHYx+f3NND68ghCu1YIoePPQN1pGRABkJ6Bus96CutRZMydTl+TvuiRW1m3n0eDl0vRPcEysqdXn+jsQPsrHMquGeXEaY4Yk4wxWcY5V/9scqOMOVUFthatyTy8QyqwZ+kDURKoMWxNKr2EeqVKcTNOajqKoBgOE28U4tdQl5p5bwCw7BWquaZSzAPlwjlithJtp3pTImSqQRrb2Z8PHGigD4RZuNX6JYj6wj7O4TFLbCO/Mn/m8R+h6rYSUb3ekokRY6f/YukArN979jcW+V/S8g0eT/N3VN3kTqWbQ428m9/8k0P/1aIhF36PccEl6EhOcAUCrXKZXXWS3XKd2vc/TRBG9O5ELC17MmWubD2nKhUKZa26Ba2+D3P+4/MNCFwg59oWVeYhkzgN/JDR8deKBoD7Y+ljEjGZ0sosXVTvbc6RHirr2reNy1OXd6pJsQ+gqjk8VWFYmHrwBzW/n+uMPFiRwHB2I7ih8ciHFxIkd/3Omk5tCDV1t+2nNu5sxxpDFNx+huNhVT3/zMDz8usXC3ddaHBj1GHj/As08fwTS7Kt1HBTmyN29vdwAw+/wbwLVOJ3uAD1wi/dUH7Qei66PfyuRj4Ik9is+hglfbkbfR3cnZm7chlUWLdwmprtCohX4HUtlOcQjLYCu+fzGJH2QRKvP3UNz8bWk1qMxjGTOMThZ3kvgLI5AzFfo379UAAAAASUVORK5CYII=",
"caption": "Teste"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
```

#### Descrição de campos observada

- ➡️ “body”: Imagem em base64.
- ➡️ “caption”: Legenda.

#### Notas do artigo

🧩 Enviar status de Imagem.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendImageStatus
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"body": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAABHNCSVQICAgIfAhkiAAAAAlwSFlzAAAApgAAAKYB3X3/OAAAABl0RVh0U29mdHdhcmUAd3d3Lmlua3NjYXBlLm9yZ5vuPBoAAANCSURBVEiJtZZPbBtFFMZ/M7ubXdtdb1xSFyeilBapySVU8h8OoFaooFSqiihIVIpQBKci6KEg9Q6H9kovIHoCIVQJJCKE1ENFjnAgcaSGC6rEnxBwA04Tx43t2FnvDAfjkNibxgHxnWb2e/u992bee7tCa00YFsffekFY+nUzFtjW0LrvjRXrCDIAaPLlW0nHL0SsZtVoaF98mLrx3pdhOqLtYPHChahZcYYO7KvPFxvRl5XPp1sN3adWiD1ZAqD6XYK1b/dvE5IWryTt2udLFedwc1+9kLp+vbbpoDh+6TklxBeAi9TL0taeWpdmZzQDry0AcO+jQ12RyohqqoYoo8RDwJrU+qXkjWtfi8Xxt58BdQuwQs9qC/afLwCw8tnQbqYAPsgxE1S6F3EAIXux2oQFKm0ihMsOF71dHYx+f3NND68ghCu1YIoePPQN1pGRABkJ6Bus96CutRZMydTl+TvuiRW1m3n0eDl0vRPcEysqdXn+jsQPsrHMquGeXEaY4Yk4wxWcY5V/9scqOMOVUFthatyTy8QyqwZ+kDURKoMWxNKr2EeqVKcTNOajqKoBgOE28U4tdQl5p5bwCw7BWquaZSzAPlwjlithJtp3pTImSqQRrb2Z8PHGigD4RZuNX6JYj6wj7O4TFLbCO/Mn/m8R+h6rYSUb3ekokRY6f/YukArN979jcW+V/S8g0eT/N3VN3kTqWbQ428m9/8k0P/1aIhF36PccEl6EhOcAUCrXKZXXWS3XKd2vc/TRBG9O5ELC17MmWubD2nKhUKZa26Ba2+D3P+4/MNCFwg59oWVeYhkzgN/JDR8deKBoD7Y+ljEjGZ0sosXVTvbc6RHirr2reNy1OXd6pJsQ+gqjk8VWFYmHrwBzW/n+uMPFiRwHB2I7ih8ciHFxIkd/3Omk5tCDV1t+2nNu5sxxpDFNx+huNhVT3/zMDz8usXC3ddaHBj1GHj/As08fwTS7Kt1HBTmyN29vdwAw+/wbwLVOJ3uAD1wi/dUH7Qei66PfyuRj4Ik9is+hglfbkbfR3cnZm7chlUWLdwmprtCohX4HUtlOcQjLYCu+fzGJH2QRKvP3UNz8bWk1qMxjGTOMThZ3kvgLI5AzFfo379UAAAAASUVORK5CYII=",
"caption": "Teste"
}
➡️ “body”: Imagem em base64.
➡️ “caption”: Legenda.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendImageStatus',
"body": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAABHNCSVQICAgIfAhkiAAAAAlwSFlzAAAApgAAAKYB3X3/OAAAABl0RVh0U29mdHdhcmUAd3d3Lmlua3NjYXBlLm9yZ5vuPBoAAANCSURBVEiJtZZPbBtFFMZ/M7ubXdtdb1xSFyeilBapySVU8h8OoFaooFSqiihIVIpQBKci6KEg9Q6H9kovIHoCIVQJJCKE1ENFjnAgcaSGC6rEnxBwA04Tx43t2FnvDAfjkNibxgHxnWb2e/u992bee7tCa00YFsffekFY+nUzFtjW0LrvjRXrCDIAaPLlW0nHL0SsZtVoaF98mLrx3pdhOqLtYPHChahZcYYO7KvPFxvRl5XPp1sN3adWiD1ZAqD6XYK1b/dvE5IWryTt2udLFedwc1+9kLp+vbbpoDh+6TklxBeAi9TL0taeWpdmZzQDry0AcO+jQ12RyohqqoYoo8RDwJrU+qXkjWtfi8Xxt58BdQuwQs9qC/afLwCw8tnQbqYAPsgxE1S6F3EAIXux2oQFKm0ihMsOF71dHYx+f3NND68ghCu1YIoePPQN1pGRABkJ6Bus96CutRZMydTl+TvuiRW1m3n0eDl0vRPcEysqdXn+jsQPsrHMquGeXEaY4Yk4wxWcY5V/9scqOMOVUFthatyTy8QyqwZ+kDURKoMWxNKr2EeqVKcTNOajqKoBgOE28U4tdQl5p5bwCw7BWquaZSzAPlwjlithJtp3pTImSqQRrb2Z8PHGigD4RZuNX6JYj6wj7O4TFLbCO/Mn/m8R+h6rYSUb3ekokRY6f/YukArN979jcW+V/S8g0eT/N3VN3kTqWbQ428m9/8k0P/1aIhF36PccEl6EhOcAUCrXKZXXWS3XKd2vc/TRBG9O5ELC17MmWubD2nKhUKZa26Ba2+D3P+4/MNCFwg59oWVeYhkzgN/JDR8deKBoD7Y+ljEjGZ0sosXVTvbc6RHirr2reNy1OXd6pJsQ+gqjk8VWFYmHrwBzW/n+uMPFiRwHB2I7ih8ciHFxIkd/3Omk5tCDV1t+2nNu5sxxpDFNx+huNhVT3/zMDz8usXC3ddaHBj1GHj/As08fwTS7Kt1HBTmyN29vdwAw+/wbwLVOJ3uAD1wi/dUH7Qei66PfyuRj4Ik9is+hglfbkbfR3cnZm7chlUWLdwmprtCohX4HUtlOcQjLYCu+fzGJH2QRKvP3UNz8bWk1qMxjGTOMThZ3kvgLI5AzFfo379UAAAAASUVORK5CYII=",
"caption": "Teste"
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));

### API Enviar Status de Vídeo

- URL helper: `https://help.resolv.chat/principal/apis/extras/api-enviar-status-de-video/`
- Breadcrumb: `Principal > APIs > Extras > API Enviar Status de Vídeo`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendVideoStatus`
- Path(s):
  - `/api/messages/whatsmeow/sendVideoStatus`
- Campos detectados: `body, caption`

#### Payload / parâmetros

```json
{
"body": "data:video/mp4;base64,Akd9300...",
"caption": "Teste"
}
➡️ “body”: Vídeo em base64.
➡️ “caption”: Legenda.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendVideoStatus',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"body": "data:video/mp4;base64,Akd9300...",
"caption": "Teste"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
```

#### Descrição de campos observada

- ➡️ “body”: Vídeo em base64.
- ➡️ “caption”: Legenda.

#### Notas do artigo

🧩 Enviar status de vídeo.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendVideoStatus
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"body": "data:video/mp4;base64,Akd9300...",
"caption": "Teste"
}
➡️ “body”: Vídeo em base64.
➡️ “caption”: Legenda.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendVideoStatus',
"body": "data:video/mp4;base64,Akd9300...",
"caption": "Teste"
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));

### API Horário de Expediente

- URL helper: `https://help.resolv.chat/principal/apis/extras/api-horario-de-expediente/`
- Breadcrumb: `Principal > APIs > Extras > API Horário de Expediente`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/queue`
- Path(s):
  - `/api/queue`
- Campos detectados: `queueId`

#### Payload / parâmetros

```json
{
"queueId": 1
}
➡️ “queueId”: ID da fila
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/queue',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"queueId": 1
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
```

#### Descrição de campos observada

- ➡️ “queueId”: ID da fila

#### Notas do artigo

🧩 Verifica o horário de expediente de uma fila.
Dentro do horário retorna "isOpen": true
Fora do horário retorna "isOpen": false
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/queue
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"queueId": 1
}
➡️ “queueId”: ID da fila
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/queue',
"queueId": 1
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);

### API Ligação (Somente Chamar)

- URL helper: `https://help.resolv.chat/principal/apis/extras/api-ligacao-somente-chamar/`
- Breadcrumb: `Principal > APIs > Extras > API Ligação (Somente Chamar)`
- API/tipo: `Básica`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/callOffer`
- Path(s):
  - `/api/messages/callOffer`
- Campos detectados: `number`

#### Payload / parâmetros

```json
{
"number": "5511956622626"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/callOffer',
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).

#### Notas do artigo

🧩 Faz ligação para o número definido, somente chamar.
API: Básica
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/callOffer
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
'https://api.resolv.chat/api/messages/callOffer',
"number": "5511956622626"
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## FAQ API

### FAQ API

- URL helper: `https://help.resolv.chat/principal/apis/faq-api/`
- Breadcrumb: `Principal > APIs > FAQ API`
- API/tipo: `não informado`
- Método(s): `GET, POST, PUT, DELETE`
- Path(s):
  - `/api/tickets/updateAPI`
  - `/api/{recurso}`
- Campos detectados: `não detectado`

#### Notas do artigo

P: Fiz a chamada mas recebi erro de autenticação. O que verificar primeiro? R: O token de autenticação da API é o token da conexão — não é um token global da conta. Cada conexão tem o seu próprio token, configurado em Conexões → Integrações → Token da Conexão . O header da requisição deve ser Authorization: Bearer {seu_token_aqui}
. Verifique se está usando o token da conexão correta para a operação desejada.
P: Preciso habilitar algo antes de usar as APIs? R: Sim. Dois pré-requisitos obrigatórios: (1) a conexão precisa ter um token definido em Conexões → Integrações → Token da Conexão ; (2) a funcionalidade API Externa precisa estar habilitada no plano. Se qualquer um dos dois estiver faltando, a chamada retorna erro. Entre em contato com o suporte da plataforma se precisar habilitar a API Externa.
P: Como confirmar que minhas credenciais estão corretas antes de testar endpoints complexos? R: Use o endpoint de Status da Conexão — ele só exige o token e retorna o estado atual da conexão (online/offline). Se retornar dados, autenticação e endpoint estão corretos. Se retornar erro, o problema está nas credenciais ou na URL base.
P: Qual a URL base das APIs e como montar o endpoint? R: A URL base é o backendURL
da sua instância (disponível nas configurações da plataforma). Cada API tem seu path específico documentado. Estrutura completa: https://{backendURL}/api/{recurso}
. Verifique sempre: (1) URL base correta para sua instância, (2) path exato do endpoint, (3) método HTTP correto (GET, POST, PUT, DELETE).
P: Posso usar o mesmo token em duas conexões diferentes? R: Não. Cada token deve ser único por conexão. Usar o mesmo token em duas conexões gera conflito e a API pode retornar erro ou responder de forma inesperada.
P: Como envio o payload? O formato importa? R: O payload deve ser JSON com Content-Type: application/json
. Atenção ao tipo de cada campo. Payload malformado gera erro 422 ou similar. Sempre valide o JSON antes de enviar.
P: A API retornou erro 404. O que significa? R: O endpoint não foi encontrado. Causas mais comuns: URL base errada, path do endpoint com erro de digitação, ou o recurso buscado não existe. Verifique a URL completa caractere por caractere comparando com a documentação.
P: Tentei enviar mensagem e recebi Message Undeliverable
. Por quê? R: A mensagem saiu do servidor mas não foi entregue ao destinatário. Causas: (1) o cliente bloqueou seu número; (2) o número não tem WhatsApp ativo; (3) para canais oficiais, a janela de 24h está fechada e você não usou Mensagem Template.
P: O que é a janela de 24 horas e quando ela bloqueia minha API? R: Em canais oficiais, a Meta só permite mensagens livres enquanto o cliente respondeu nos últimos 24h. Se a janela estiver fechada, apenas Mensagem Template aprovada pode ser enviada. Em canais não oficiais essa regra não se aplica formalmente.
P: Preciso enviar uma mensagem para um cliente que não interagiu há mais de 24h. Como fazer via API? R: Use a API de Mensagem Template (disponível para canais oficiais). O template precisa estar previamente aprovado pela Meta. Após o cliente responder, a janela de 24h reabre e mensagens livres voltam a funcionar.
P: Recebi erro #131008 Required parameter is missing
. O que fazer? R: Esse erro é específico da API Oficial. Um campo obrigatório do Template não foi enviado. Verifique na Meta quantas variáveis o template aprovado exige e certifique-se de que o payload contém todas elas preenchidas.
P: Recebi erro #132000 Number of parameters does not match
. O que fazer? R: Esse erro é específico da API Oficial. A quantidade de variáveis enviadas é diferente da quantidade que o template exige. Confira o template aprovado na Meta e ajuste o número de parâmetros no payload para bater exatamente.
P: Como transferir um ticket para outra fila via API? R: Use o endpoint de atualização de ticket ( PUT /api/tickets/updateAPI
) passando o novo queueId
. O ticket continua aberto e vai para a fila especificada.
P: Como depurar uma chamada API que não está funcionando? R: Sequência recomendada: (1) verifique autenticação com o endpoint de Status da Conexão; (2) confirme método HTTP (POST, GET, PUT, DELETE); (3) confira a URL completa; (4) o cabeçalho deve conter Authorization: Bearer {token_da_conexao}; (5) valide o JSON do payload; (6) teste com o mínimo de campos obrigatórios; (7) leia o corpo completo da resposta de erro — geralmente contém o motivo exato.
P: O cliente diz que a integração funcionava e parou de funcionar do nada.
◽ 1. Primeira checagem: status da conexão em Conexões. Se caiu para QR Code, toda a integração para — nenhuma mensagem sai nem entra até reconectar.
◽ 2. Segunda: o token mudou? Token é por conexão. Se a conexão foi recriada (excluída e readicionada), o token muda e o antigo passa a retornar 401.

## Filas

### Filas

- URL helper: `https://help.resolv.chat/principal/apis/filas/`
- Breadcrumb: `Principal > APIs > Filas`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

### API Obter Filas da Empresa

- URL helper: `https://help.resolv.chat/principal/apis/filas/api-obter-filas-da-empresa/`
- Breadcrumb: `Principal > APIs > Filas > API Obter Filas da Empresa`
- API/tipo: `Todas`
- Método(s): `GET`
- URL(s):
  - `https://api.resolv.chat/api/company/queues`
- Path(s):
  - `/api/company/queues`
- Campos detectados: `não detectado`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ sem payload

#### Notas do artigo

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
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## Mensagem

### Mensagem

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/`
- Breadcrumb: `Principal > APIs > Mensagem`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

### API Digitando…

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-digitando/`
- Breadcrumb: `Principal > APIs > Mensagem > API Digitando…`
- API/tipo: `Básica`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/isTyping`
- Path(s):
  - `/api/messages/isTyping`
- Campos detectados: `number, tempo`

#### Payload / parâmetros

```json
{
"number": "5511956622626",
"tempo": 5000
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “tempo”: somente número (1000 corresponde a 1 segundo).
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “tempo”: somente número (1000 corresponde a 1 segundo).

#### Notas do artigo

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
"number": "5511956622626",
"tempo": 5000,
}',
'Content-Type: application/json',

### API Digitando….

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-digitando-pro/`
- Breadcrumb: `Principal > APIs > Mensagem > API Digitando….`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendComposingPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendComposingPRO`
- Campos detectados: `body, caption, number`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “body”: composing
- ➡️ “caption”: “” para ficar digitando…, e audio

#### Notas do artigo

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

### API Gravando…

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-gravando/`
- Breadcrumb: `Principal > APIs > Mensagem > API Gravando…`
- API/tipo: `Básica`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/isRecording`
- Path(s):
  - `/api/messages/isRecording`
- Campos detectados: `number, tempo`

#### Payload / parâmetros

```json
{
"number": "5511956622626",
"tempo": 5000
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “tempo”: somente número (1000 corresponde a 1 segundo).
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “tempo”: somente número (1000 corresponde a 1 segundo).

#### Notas do artigo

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
"number": "5511956622626",
"tempo": 5000,
}',
'Content-Type: application/json',

### API Gravando….

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-gravando-pro/`
- Breadcrumb: `Principal > APIs > Mensagem > API Gravando….`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendComposingPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendComposingPRO`
- Campos detectados: `body, caption, number`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “body”: composing
- ➡️ “caption”: audio

#### Notas do artigo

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

### API Mensagem de Texto

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-de-texto/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem de Texto`
- API/tipo: `Básica, Pro`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/send`
- Path(s):
  - `/api/messages/send`
- Campos detectados: `body, number, openTicket, queueId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “ openTicket”:
- ➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
- ➡️ “body”: Mensagem.

#### Notas do artigo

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

### API Mensagem de Texto via LID

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-de-texto-via-lid/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem de Texto via LID`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendTextPROLid`
- Path(s):
  - `/api/messages/whatsmeow/sendTextPROLid`
- Campos detectados: `body, number, openTicket, queueId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: LID do destinatário.
- ➡️ “ openTicket”:
- ➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
- ➡️ “body”: Mensagem.

#### Notas do artigo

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

### API Web Mensagem de Texto

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-web-mensagem-de-texto/`
- Breadcrumb: `Principal > APIs > Mensagem > API Web Mensagem de Texto`
- API/tipo: `WebChat`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/webchat/messages/send`
- Path(s):
  - `/api/webchat/messages/send`
- Campos detectados: `body, sessionId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “sessionId”: Identificador único da sessão do visitante no widget. É gerado pelo widget e pode ser obtido via webhook, pela mensagem-marcador do ticket ou pela página /visitors-live.
- ➡️ “body”: Conteúdo da mensagem que será entregue ao visitante em tempo real.

#### Notas do artigo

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
"sessionId": "session_1745772400000_abc123",
"body": "Olá! Em que posso te ajudar?"
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),

### API Oficial Mensagem

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-oficial-mensagem/`
- Breadcrumb: `Principal > APIs > Mensagem > API Oficial Mensagem`
- API/tipo: `Oficial`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendOfficialData`
- Path(s):
  - `/api/messages/sendOfficialData`
- Campos detectados: `number, text`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “text”: texto da mensagem

#### Notas do artigo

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
"number": "5511956622626",
"text": "Texto API OFICIAL"
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));

### API Oficial Mensagem Template

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-oficial-mensagem-template/`
- Breadcrumb: `Principal > APIs > Mensagem > API Oficial Mensagem Template`
- API/tipo: `Oficial`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendMetaCustom`
- Path(s):
  - `/api/messages/sendMetaCustom`
- Campos detectados: `index, language, name, number, openTicket, parameters, payload, queueId, sub_type, template, text, type`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “ number “: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “ name “: nome do template idêntico ao aprovado na Meta.
- ➡️ “ language “: idioma idêntico ao aprovado na Meta.
- ➡️ “ openTicket”:
- ➡️ “ queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
- ➡️ “ template “:

#### Notas do artigo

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

### API Oficial Mensagem Template sem variável

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-oficial-mensagem-template-sem-variavel/`
- Breadcrumb: `Principal > APIs > Mensagem > API Oficial Mensagem Template sem variável`
- API/tipo: `Oficial`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendMetaCustom`
- Path(s):
  - `/api/messages/sendMetaCustom`
- Campos detectados: `language, name, number, openTicket, queueId, template`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “ number “: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “ name “: nome do template.
- ➡️ “ language “: idioma.
- ➡️ “ openTicket”:
- ➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
- ➡️ “ template “: array vazio

#### Notas do artigo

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

### API Oficial Template sem variável (Hub)

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-oficial-template-sem-variavel-hub/`
- Breadcrumb: `Principal > APIs > Mensagem > API Oficial Template sem variável (Hub)`
- API/tipo: `Oficial Hub`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendOfficial`
- Path(s):
  - `/api/messages/sendOfficial`
- Campos detectados: `language, name, number`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “name”: nome do template.
- ➡️ “language”: idioma.

#### Notas do artigo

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
"number": "5511956622626",
"name": "vars_001",
"language": "pt_BR"
}',
'Content-Type: application/json',

### API Oficial Template com variável (Hub)

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-oficial-template-com-variavel-hub/`
- Breadcrumb: `Principal > APIs > Mensagem > API Oficial Template com variável (Hub)`
- API/tipo: `Oficial Hub`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendOfficial`
- Path(s):
  - `/api/messages/sendOfficial`
- Campos detectados: `language, name, number, parameter_name, template, text, type`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “name”: nome do template.
- ➡️ “language”: idioma.
- ➡️ “template”:

#### Notas do artigo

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

### API Oficial Template Customizado (Hub)

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-oficial-template-customizado-hub/`
- Breadcrumb: `Principal > APIs > Mensagem > API Oficial Template Customizado (Hub)`
- API/tipo: `Oficial Hub`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendOfficialCustom`
- Path(s):
  - `/api/messages/sendOfficialCustom`
- Campos detectados: `image, index, language, link, name, number, parameters, payload, sub_type, template, type`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “name”: nome do template.
- ➡️ “language”: idioma.
- ➡️ “template”:

#### Notas do artigo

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

### API Mensagem Interna

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-interna/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem Interna`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/internal/send`
- Path(s):
  - `/api/messages/internal/send`
- Campos detectados: `body, ticketId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “ticketId”: ID do Ticket.
- ➡️ “body”: Mensagem Interna.

#### Notas do artigo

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

### API Mensagem para Grupos

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-para-grupos/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem para Grupos`
- API/tipo: `Básica`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendGroup`
- Path(s):
  - `/api/messages/sendGroup`
- Campos detectados: `body, number, openTicket, queueId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum ,
- ➡️ “ openTicket”:
- ➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
- ➡️ “body”: Mensagem.

#### Notas do artigo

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

### API Mensagem para Grupos

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-para-grupos-pro/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem para Grupos`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendTextGroupPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendTextGroupPRO`
- Campos detectados: `body, number, openTicket, queueId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum .
- ➡️ “ openTicket”:
- ➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
- ➡️ “body”: Mensagem.

#### Notas do artigo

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

### API Mensagem de Lista

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-de-lista/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem de Lista`
- API/tipo: `Básica`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendList`
- Path(s):
  - `/api/messages/sendList`
- Campos detectados: `body, buttonLabel, description, id, number, optionList, options, title`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “body”: texto logo acima do botão.
- ➡️ “buttonLabel”: texto do botão que ao clicar exibe as opções da lista.
- ➡️ “options”: cada opção da lista, sendo que:

#### Notas do artigo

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

### API Mensagem de Lista

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-de-lista-pro/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem de Lista`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendListPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendListPRO`
- Campos detectados: `ButtonText, Desc, List, RowId, TopText, body, desc, number, openTicket, title`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “ number ”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “ Desc ”: texto logo acima do botão.
- ➡️ “ ButtonText ”: texto do botão que ao clicar exibe as opções da lista.
- ➡️ “ TopText ”: texto logo acima das opções.
- ➡️ “ List ”: cada opção da lista, sendo que:

#### Notas do artigo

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

### API Oficial Mensagem de Lista

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-oficial-mensagem-de-lista/`
- Breadcrumb: `Principal > APIs > Mensagem > API Oficial Mensagem de Lista`
- API/tipo: `Oficial`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendInteractive`
- Path(s):
  - `/api/messages/sendInteractive`
- Campos detectados: `action, body, button, description, footer, header, id, number, rows, sections, text, title, type`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “ number ”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “ type ”: list
- ➡️ “ header “:
- ➡️ “ body “:
- ➡️ “ footer “:
- ➡️ “ action ”:
- ➡️ “ button ”: texto do botão que ao clicar exibe as opções da lista.

#### Notas do artigo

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

### API Mensagem via Flowbuilder

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-via-flowbuilder/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem via Flowbuilder`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/flowbuilderStart`
- Path(s):
  - `/api/messages/flowbuilderStart`
- Campos detectados: `number, queueId`

#### Payload / parâmetros

```json
{
"number": "5511956622626",
"queueId": "3"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “queueId”: ID da fila que está vinculada ao fluxo desejado.
📌 Atenção: ao chamar essa API, o ticket será transferido para o status Aguardando .
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “queueId”: ID da fila que está vinculada ao fluxo desejado.

#### Notas do artigo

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
"number": "5511956622626",
"queueId": "3"

### API Mensagem via Typebot

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-mensagem-via-typebot/`
- Breadcrumb: `Principal > APIs > Mensagem > API Mensagem via Typebot`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/typebotStart`
- Path(s):
  - `/api/messages/typebotStart`
- Campos detectados: `number, queueId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “queueId”: ID da fila que está vinculada ao fluxo desejado.

#### Notas do artigo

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
"number": "5511956622626",
"queueId": "50"
}',
'Content-Type: application/json',

### API Criar Agendamento

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-criar-agendamento/`
- Breadcrumb: `Principal > APIs > Mensagem > API Criar Agendamento`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/schedules`
- Path(s):
  - `/api/schedules`
- Campos detectados: `body, contactId, openTicket, quantasVezes, queueId, repetir, repetirTodo, sendAt, userId, whatsappId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “body”: texto da mensagem agendada.
- ➡️ “sendAt”: data de envio no formato
- ➡️ “contactId”: ID do contato.
- ➡️ “userId”: ID do usuário atendente.
- ➡️ “ openTicket”:
- ➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
- ➡️ “whatsappId”: ID da conexão remetente.
- ➡️ “repetir”:
- ➡️ “repetirTodo”:
- ➡️ “quantasVezes”: quantidade de vezes a mensagem será repetida

#### Notas do artigo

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

### API Deletar Agendamento

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-deletar-agendamento/`
- Breadcrumb: `Principal > APIs > Mensagem > API Deletar Agendamento`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/schedules/delete`
- Path(s):
  - `/api/schedules/delete`
- Campos detectados: `scheduleId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “scheduleId”: ID do agendamento realizado via API.

#### Notas do artigo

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
"scheduleId":"55"
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

### API Enviar Contato

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-enviar-contato/`
- Breadcrumb: `Principal > APIs > Mensagem > API Enviar Contato`
- API/tipo: `Básica`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendContact`
- Path(s):
  - `/api/messages/sendContact`
- Campos detectados: `address, body, company, number, optionList, phone`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “body”: Nome do contato.
- ➡️ “optionList”: dados extras sobre o contato:

#### Notas do artigo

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

### API Obter Mensagens por Protocolo

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-obter-mensagens-por-protocolo/`
- Breadcrumb: `Principal > APIs > Mensagem > API Obter Mensagens por Protocolo`
- API/tipo: `Todas`
- Método(s): `GET`
- URL(s):
  - `https://api.resolv.chat/api/tickets/messages/6126`
  - `https://api.resolv.chat/api/tickets/messages/{protocol}`
- Path(s):
  - `/api/tickets/messages/6126`
  - `/api/tickets/messages/{protocol}`
- Campos detectados: `protocol`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “protocol”: ID do protocolo.

#### Notas do artigo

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
"protocol":"6126"
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

### API Obter Mensagens Template Meta

- URL helper: `https://help.resolv.chat/principal/apis/mensagem/api-obter-mensagens-template-meta/`
- Breadcrumb: `Principal > APIs > Mensagem > API Obter Mensagens Template Meta`
- API/tipo: `Oficial`
- Método(s): `GET`
- URL(s):
  - `https://api.resolv.chat/api/whatsapptemplates`
- Path(s):
  - `/api/whatsapptemplates`
- Campos detectados: `não detectado`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ sem payload

#### Notas do artigo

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
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## Mídias

### Mídias

- URL helper: `https://help.resolv.chat/principal/apis/midias/`
- Breadcrumb: `Principal > APIs > Mídias`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

### API Enviar Imagem por URL

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-enviar-imagem-por-url/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Imagem por URL`
- API/tipo: `Básica`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendURLImage`
- Path(s):
  - `/api/messages/sendURLImage`
- Campos detectados: `body, caption, mimeType, number`

#### Payload / parâmetros

```json
{
"number": "5511956622626",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883",
"mimeType": "image/jpeg",
"caption": "teste de caption"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “body”: URL do arquivo.
➡️ “mimeType”: image/jpeg
➡️ “caption”: legenda.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendURLImage',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883",
"mimeType": "image/jpeg",
"caption": "teste de caption"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “body”: URL do arquivo.
- ➡️ “mimeType”: image/jpeg
- ➡️ “caption”: legenda.

#### Notas do artigo

🧩 Envia uma imagem a partir de uma URL.
API: Básica
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendURLImage
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883",
"mimeType": "image/jpeg",
"caption": "teste de caption"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “body”: URL do arquivo.
➡️ “mimeType”: image/jpeg
➡️ “caption”: legenda.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendURLImage',
"number": "5511956622626",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883",
"mimeType": "image/jpeg",
"caption": "teste de caption"

### API Enviar Imagem por URL

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-enviar-imagem-por-url-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Imagem por URL`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- Campos detectados: `body, caption, fileName, number, openTicket, queueId, type`

#### Payload / parâmetros

```json
{
"number": "{{celular}}",
"type": "image",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.jpeg",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: image
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: url do arquivo.
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “type”: image
- ➡️ “caption”: legenda.
- ➡️ “fileName”: nome do arquivo.
- ➡️ “ openTicket”:
- ➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
- ➡️ “body”: url do arquivo.

#### Notas do artigo

🧩 Envia uma imagem a partir de uma URL.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "{{celular}}",
"type": "image",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.jpeg",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: image
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

### API Oficial Enviar Imagem por URL

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-oficial-enviar-imagem-por-url/`
- Breadcrumb: `Principal > APIs > Mídias > API Oficial Enviar Imagem por URL`
- API/tipo: `Oficial`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/official/sendMediaByURL`
- Path(s):
  - `/api/messages/official/sendMediaByURL`
- Campos detectados: `body, caption, fileName, number, type`

#### Payload / parâmetros

```json
{
"number": "{{celular}}",
"type": "image",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.jpeg",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: image
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “body”: url do arquivo.
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “type”: image
- ➡️ “caption”: legenda.
- ➡️ “fileName”: nome do arquivo.
- ➡️ “body”: url do arquivo.

#### Notas do artigo

🧩 Envia uma imagem a partir de uma URL, estando com a Janela de Atendimento ao Cliente aberta .
API: Oficial
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/official/sendMediaByURL
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "{{celular}}",
"type": "image",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.jpeg",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: image
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/official/sendMediaByURL',
"number": "5511956622626",
"type": "image",

### API Enviar Áudio por URL

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-enviar-audio-por-url/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Áudio por URL`
- API/tipo: `Básica`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendURLAudio`
- Path(s):
  - `/api/messages/sendURLAudio`
- Campos detectados: `body, mimeType, number, ptt`

#### Payload / parâmetros

```json
{
"number": "5511956622626",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584",
"mimeType": "audio/mpeg",
"ptt": true
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “body”: URL do arquivo.
➡️ “mimeType”: audio/mpeg
➡️ “ppt”: true
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendURLAudio',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584",
"mimeType": "audio/mpeg",
"ptt": true
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “body”: URL do arquivo.
- ➡️ “mimeType”: audio/mpeg
- ➡️ “ppt”: true

#### Notas do artigo

🧩 Envia um áudio a partir de uma URL.
API: Básica
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendURLAudio
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584",
"mimeType": "audio/mpeg",
"ptt": true
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “body”: URL do arquivo.
➡️ “mimeType”: audio/mpeg
➡️ “ppt”: true
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendURLAudio',
"number": "5511956622626",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584",
"mimeType": "audio/mpeg",
"ptt": true

### API Enviar Áudio por URL

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-enviar-audio-por-url-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Áudio por URL`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- Campos detectados: `body, number, openTicket, queueId, type`

#### Payload / parâmetros

```json
{
"number": "{{celular}}",
"type": "audio",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: audio
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: url do arquivo.
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “type”: audio
- ➡️ “ openTicket”:
- ➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
- ➡️ “body”: url do arquivo.

#### Notas do artigo

🧩 Envia um áudio a partir de uma URL.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "{{celular}}",
"type": "audio",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: audio
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO',

### API Oficial Enviar Áudio por URL

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-oficial-enviar-audio-por-url/`
- Breadcrumb: `Principal > APIs > Mídias > API Oficial Enviar Áudio por URL`
- API/tipo: `Oficial`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/official/sendMediaByURL`
- Path(s):
  - `/api/messages/official/sendMediaByURL`
- Campos detectados: `body, number, type`

#### Payload / parâmetros

```json
{
"number": "{{celular}}",
"type": "audio",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: audio
➡️ “body”: url do arquivo.
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “type”: audio
- ➡️ “body”: url do arquivo.

#### Notas do artigo

🧩 Envia um áudio a partir de uma URL, estando com a Janela de Atendimento ao Cliente aberta.
API: Oficial
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/official/sendMediaByURL
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "{{celular}}",
"type": "audio",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: audio
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/official/sendMediaByURL',
"number": "5511956622626",
"type": "audio",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584"
}',
'Content-Type: application/json',

### API Enviar Áudio Base64

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-enviar-audio-base64-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Áudio Base64`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendBase64AudioWhatsmeowPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendBase64AudioWhatsmeowPRO`
- Campos detectados: `body, caption, number, openTicket, ptt, queueId`

#### Payload / parâmetros

```json
{
"number": "5511956622626",
"openTicket": "1",
"queueId": "44",
"body": "data:audio/ogg;base64,iVBORw0a",
"ptt": true,
"caption": "Aqui você pode colocar a TRANSCRIÇÃO DO ÁUDIO - Uma vez que o cliente não recebe áudio com caption, utilize para registrar o conteúdo enviado na plataforma"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: string base64
➡️ “ppt”: true
➡️ “caption”: legenda.
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “ openTicket”:
- ➡️ “body”: string base64
- ➡️ “ppt”: true
- ➡️ “caption”: legenda.

#### Notas do artigo

🧩 Envia um áudio a partir do formato base64.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendBase64AudioWhatsmeowPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"openTicket": "1",
"queueId": "44",
"body": "data:audio/ogg;base64,iVBORw0a",
"ptt": true,
"caption": "Aqui você pode colocar a TRANSCRIÇÃO DO ÁUDIO - Uma vez que o cliente não recebe áudio com caption, utilize para registrar o conteúdo enviado na plataforma"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: string base64
➡️ “ppt”: true
➡️ “caption”: legenda.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendBase64AudioWhatsmeowPRO',

### API Enviar Vídeo por URL

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-enviar-video-por-url/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Vídeo por URL`
- API/tipo: `Básica`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendURLVideo`
- Path(s):
  - `/api/messages/sendURLVideo`
- Campos detectados: `body, caption, number`

#### Payload / parâmetros

```json
{
"number": "5511956622626",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4",
"caption": "Teste de Caption"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “body”: URL do arquivo.
➡️ “caption”: legenda.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendURLVideo',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4",
"caption": "Teste de Caption"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “body”: URL do arquivo.
- ➡️ “caption”: legenda.

#### Notas do artigo

🧩 Envia um vídeo a partir de uma URL , com opção de legenda.
API: Básica
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendURLVideo
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4",
"caption": "Teste de Caption"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “body”: URL do arquivo.
➡️ “caption”: legenda.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendURLVideo',
"number": "5511956622626",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4",
"caption": "Teste de Caption"
}',
'Content-Type: application/json',

### API Enviar Vídeo por URL

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-enviar-video-por-url-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Vídeo por URL`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- Campos detectados: `body, caption, fileName, number, openTicket, queueId, type`

#### Payload / parâmetros

```json
{
"number": "{{celular}}",
"type": "video",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.mp4",
"openTicket": "1",
"queueId": "44",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: video
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: url do arquivo.
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “type”: video
- ➡️ “caption”: legenda.
- ➡️ “fileName”: nome do arquivo.
- ➡️ “ openTicket”:
- ➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
- ➡️ “body”: url do arquivo.

#### Notas do artigo

🧩 Envia um vídeo a partir de uma URL.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "{{celular}}",
"type": "video",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.mp4",
"openTicket": "1",
"queueId": "44",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: video
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

### API Oficial Enviar Vídeo por URL

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-oficial-enviar-video-por-url/`
- Breadcrumb: `Principal > APIs > Mídias > API Oficial Enviar Vídeo por URL`
- API/tipo: `Oficial`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/official/sendMediaByURL`
- Path(s):
  - `/api/messages/official/sendMediaByURL`
- Campos detectados: `body, caption, fileName, number, type`

#### Payload / parâmetros

```json
{
"number": "{{celular}}",
"type": "video",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.mp4",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: video
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “body”: url do arquivo.
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “type”: video
- ➡️ “caption”: legenda.
- ➡️ “fileName”: nome do arquivo.
- ➡️ “body”: url do arquivo.

#### Notas do artigo

🧩 Envia um vídeo a partir de uma URL, estando com a Janela de Atendimento ao Cliente aberta .
API: Oficial
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/official/sendMediaByURL
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "{{celular}}",
"type": "video",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.mp4",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: video
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/official/sendMediaByURL',
"number": "5511956622626",
"type": "video",

### API Enviar Documento por URL

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-enviar-documento-por-url/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Documento por URL`
- API/tipo: `Básica`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/sendURLDocument`
- Path(s):
  - `/api/messages/sendURLDocument`
- Campos detectados: `body, caption, fileName, mimeType, number`

#### Payload / parâmetros

```json
{
"number": "5511956622626",
"body": "https://minhaurl.com.br/meuarquivo.pdf",
"fileName": "TESTE DE NOME",
"mimeType": "application/pdf",
"caption": "Caption"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “body”: URL do arquivo.
➡️ “fileName”: nome do arquivo.
➡️ “mimeType”: application/pdf
➡️ “caption”: legenda.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendURLDocument',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626",
"body": "https://minhaurl.com.br/meuarquivo.pdf",
"fileName": "TESTE DE NOME",
"mimeType": "application/pdf",
"caption": "Caption"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “body”: URL do arquivo.
- ➡️ “fileName”: nome do arquivo.
- ➡️ “mimeType”: application/pdf
- ➡️ “caption”: legenda.

#### Notas do artigo

🧩 Envia um documento a partir de uma URL , com opção de legenda.
API: Básica
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/sendURLDocument
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626",
"body": "https://minhaurl.com.br/meuarquivo.pdf",
"fileName": "TESTE DE NOME",
"mimeType": "application/pdf",
"caption": "Caption"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “body”: URL do arquivo.
➡️ “fileName”: nome do arquivo.
➡️ “mimeType”: application/pdf
➡️ “caption”: legenda.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/sendURLDocument',
"number": "5511956622626",
"body": "https://minhaurl.com.br/meuarquivo.pdf",

### API Enviar Documento por URL

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-enviar-documento-por-url-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Documento por URL`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO`
- Campos detectados: `body, caption, fileName, number, openTicket, queueId, type`

#### Payload / parâmetros

```json
{
"number": "{{celular}}",
"type": "document",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.pdf",
"openTicket": "1",
"queueId": "44",
"body": "https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: document
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: url do arquivo.
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “type”: document
- ➡️ “caption”: legenda.
- ➡️ “fileName”: nome do arquivo.
- ➡️ “ openTicket”:
- ➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
- ➡️ “body”: url do arquivo.

#### Notas do artigo

🧩 Envia um documento a partir de uma URL.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "{{celular}}",
"type": "document",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.pdf",
"openTicket": "1",
"queueId": "44",
"body": "https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: document
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.

### API Oficial Enviar Documento por URL

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-oficial-enviar-documento-por-url/`
- Breadcrumb: `Principal > APIs > Mídias > API Oficial Enviar Documento por URL`
- API/tipo: `Oficial`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/official/sendMediaByURL`
- Path(s):
  - `/api/messages/official/sendMediaByURL`
- Campos detectados: `body, caption, fileName, number, type`

#### Payload / parâmetros

```json
{
"number": "{{celular}}",
"type": "document",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.pdf",
"body": "https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: document
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “body”: url do arquivo.
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “type”: document
- ➡️ “caption”: legenda.
- ➡️ “fileName”: nome do arquivo.
- ➡️ “body”: url do arquivo.

#### Notas do artigo

🧩 Envia um documento a partir de uma URL, estando com a Janela de Atendimento ao Cliente aberta .
API: Oficial
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/official/sendMediaByURL
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "{{celular}}",
"type": "document",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.pdf",
"body": "https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “type”: document
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/official/sendMediaByURL',
"number": "5511956622626",
"type": "document",

### API Enviar Arquivos

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-enviar-arquivos/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Arquivos`
- API/tipo: `Básica, Pro`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/send`
- Path(s):
  - `/api/messages/send`
- Campos detectados: `openTicket`

#### Payload / parâmetros

```json
array(
'medias'=> new CURLFILE('IMAGEM.JPEG'),
'number' => '5511956622626',
'openTicket' => '0',
'queueId' => '0',
'body' => 'Teste'
)
➡️ “medias”: arquivo.
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: legenda.
```

#### Descrição de campos observada

- ➡️ “medias”: arquivo.
- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
- ➡️ “ openTicket”:
- ➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
- ➡️ “body”: legenda.

#### Notas do artigo

🧩 Envia um arquivo a partir de um upload de uma programação , com opção de abrir ticket e direcionar à fila.
API: Básica, Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/send
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
array(
'medias'=> new CURLFILE('IMAGEM.JPEG'),
'number' => '5511956622626',
'openTicket' => '0',
'queueId' => '0',
'body' => 'Teste'
)
➡️ “medias”: arquivo.
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
➡️ “queueId”: ID da fila desejada ( Só funciona quando "openTicket": "1"
)
➡️ “body”: legenda.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/send',

### API Web Enviar Arquivos

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-web-enviar-arquivos/`
- Breadcrumb: `Principal > APIs > Mídias > API Web Enviar Arquivos`
- API/tipo: `WebChat`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/webchat/messages/send`
- Path(s):
  - `/api/webchat/messages/send`
- Campos detectados: `não detectado`

#### Payload / parâmetros

```json
array(
'sessionId' => 'session_1745772400000_abc123',
'body' => 'Segue o documento solicitado',
'medias[0]' => new CURLFile('/caminho/arquivo.pdf'),
'medias[1]' => new CURLFile('/caminho/imagem.png')
)
➡️ “sessionId”: Identificador único da sessão do visitante no widget. É gerado pelo widget e pode ser obtido via webhook, pela mensagem-marcador do ticket ou pela página /visitors-live.
➡️ “body”: Texto opcional. Quando informado, vira a legenda do primeiro arquivo . Os demais arquivos usam “Arquivo: <nome-original>” como legenda padrão.
➡️ “medias”: Arquivo(s) a serem enviados. Pode ser repetido para enviar vários arquivos na mesma requisição. Tamanho máximo de 20 MB por arquivo. O tipo (imagem, vídeo, áudio ou documento) é detectado automaticamente pelo mimetype.
⚠️ Extensões permitidas: .jpg .png .gif .webp .mp4 .webm .mp3 .ogg .pdf .doc .docx .xls .xlsx .csv . MIME types aceitos: image/*, video/*, audio/*, application/pdf, application/msword, entre outros.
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
CURLOPT_POSTFIELDS => array(
'sessionId' => 'session_1745772400000_abc123',
'body' => 'Segue o documento solicitado',
'medias[0]' => new CURLFile('/caminho/arquivo.pdf'),
'medias[1]' => new CURLFile('/caminho/imagem.png')
),
CURLOPT_HTTPHEADER => array(
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
```

#### Descrição de campos observada

- ➡️ “sessionId”: Identificador único da sessão do visitante no widget. É gerado pelo widget e pode ser obtido via webhook, pela mensagem-marcador do ticket ou pela página /visitors-live.
- ➡️ “body”: Texto opcional. Quando informado, vira a legenda do primeiro arquivo . Os demais arquivos usam “Arquivo: <nome-original>” como legenda padrão.
- ➡️ “medias”: Arquivo(s) a serem enviados. Pode ser repetido para enviar vários arquivos na mesma requisição. Tamanho máximo de 20 MB por arquivo. O tipo (imagem, vídeo, áudio ou documento) é detectado automaticamente pelo mimetype.

#### Notas do artigo

🧩 Enviar uma mensagem com arquivo(s) de mídia (imagem, vídeo, áudio ou documento) para um visitante ativo no widget WebChat. Aceita um ou mais arquivos por requisição via multipart/form-data .
API: WebChat
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/webchat/messages/send
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
array(
'sessionId' => 'session_1745772400000_abc123',
'body' => 'Segue o documento solicitado',
'medias[0]' => new CURLFile('/caminho/arquivo.pdf'),
'medias[1]' => new CURLFile('/caminho/imagem.png')
)
➡️ “sessionId”: Identificador único da sessão do visitante no widget. É gerado pelo widget e pode ser obtido via webhook, pela mensagem-marcador do ticket ou pela página /visitors-live.
➡️ “body”: Texto opcional. Quando informado, vira a legenda do primeiro arquivo . Os demais arquivos usam “Arquivo: <nome-original>” como legenda padrão.
➡️ “medias”: Arquivo(s) a serem enviados. Pode ser repetido para enviar vários arquivos na mesma requisição. Tamanho máximo de 20 MB por arquivo. O tipo (imagem, vídeo, áudio ou documento) é detectado automaticamente pelo mimetype.
⚠️ Extensões permitidas: .jpg .png .gif .webp .mp4 .webm .mp3 .ogg .pdf .doc .docx .xls .xlsx .csv . MIME types aceitos: image/*, video/*, audio/*, application/pdf, application/msword, entre outros.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/webchat/messages/send',
'sessionId' => 'session_1745772400000_abc123',
'body' => 'Segue o documento solicitado',
'medias[0]' => new CURLFile('/caminho/arquivo.pdf'),
'medias[1]' => new CURLFile('/caminho/imagem.png')

### API Enviar Imagem por URL para Grupos

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-enviar-imagem-por-url-para-grupos-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Imagem por URL para Grupos`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Campos detectados: `body, caption, fileName, number, openTicket, queueId, type`

#### Payload / parâmetros

```json
{
"number": "120363176602447147@g.us",
"type": "image",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.jpeg",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
➡️ “type”: image
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: url do arquivo.
```

#### Descrição de campos observada

- ➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
- ➡️ “type”: image
- ➡️ “caption”: legenda.
- ➡️ “fileName”: nome do arquivo.
- ➡️ “ openTicket”:
- ➡️ “body”: url do arquivo.

#### Notas do artigo

🧩 Envia uma imagem a partir de uma URL para um grupo específico.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "120363176602447147@g.us",
"type": "image",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.jpeg",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
➡️ “type”: image
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO',

### API Enviar Áudio por URL para Grupos

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-enviar-audio-por-url-para-grupos-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Áudio por URL para Grupos`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Campos detectados: `body, number, openTicket, queueId, type`

#### Payload / parâmetros

```json
{
"number": "120363176602447147@g.us",
"type": "audio",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
➡️ “type”: audio
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: url do arquivo.
```

#### Descrição de campos observada

- ➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
- ➡️ “type”: audio
- ➡️ “ openTicket”:
- ➡️ “body”: url do arquivo.

#### Notas do artigo

🧩 Envia um áudio a partir de uma URL para um grupo específico.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "120363176602447147@g.us",
"type": "audio",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/raycbyurlc6xybynm84b41mw?v=1701959327584"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
➡️ “type”: audio
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO',

### API Enviar Vídeo por URL para Grupos

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-enviar-video-por-url-para-grupos-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Vídeo por URL para Grupos`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Campos detectados: `body, caption, fileName, number, openTicket, queueId, type`

#### Payload / parâmetros

```json
{
"number": "120363176602447147@g.us",
"type": "video",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.mp4",
"openTicket": "1",
"queueId": "44",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
➡️ “type”: video
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: url do arquivo.
```

#### Descrição de campos observada

- ➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
- ➡️ “type”: video
- ➡️ “caption”: legenda.
- ➡️ “fileName”: nome do arquivo.
- ➡️ “ openTicket”:
- ➡️ “body”: url do arquivo.

#### Notas do artigo

🧩 Envia um vídeo a partir de uma URL para um grupo específico.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "120363176602447147@g.us",
"type": "video",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.mp4",
"openTicket": "1",
"queueId": "44",
"body": "https://video-previews.elements.envatousercontent.com/h264-video-previews/7ab0b4d4-7df3-4125-b020-cb5903a2f66f/40313112.mp4"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
➡️ “type”: video
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO',

### API Enviar Documento por URL para Grupos

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-enviar-documento-por-url-para-grupos-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Documento por URL para Grupos`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Campos detectados: `body, caption, fileName, number, openTicket, queueId, type`

#### Payload / parâmetros

```json
{
"number": "120363176602447147@g.us",
"type": "document",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.pdf",
"openTicket": "1",
"queueId": "44",
"body": "https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
➡️ “type”: document
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: url do arquivo.
```

#### Descrição de campos observada

- ➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
- ➡️ “type”: document
- ➡️ “caption”: legenda.
- ➡️ “fileName”: nome do arquivo.
- ➡️ “ openTicket”:
- ➡️ “body”: url do arquivo.

#### Notas do artigo

🧩 Envia um documento a partir de uma URL para um grupo específico.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "120363176602447147@g.us",
"type": "document",
"caption": "Aqui vai minha legenda",
"fileName": "algumnome.pdf",
"openTicket": "1",
"queueId": "44",
"body": "https://livraria-camara-leg.usrfiles.com/ugd/5ca0e9_77426ca451ec4f60b14af67f925f038e.pdf"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
➡️ “type”: document
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: url do arquivo.
PHP
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO',

### API Enviar Arquivos por URL para Grupos

- URL helper: `https://help.resolv.chat/principal/apis/midias/api-enviar-arquivos-por-url-para-grupos-pro/`
- Breadcrumb: `Principal > APIs > Mídias > API Enviar Arquivos por URL para Grupos`
- API/tipo: `não informado`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Path(s):
  - `/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO`
- Campos detectados: `body, caption, fileName, number, openTicket, queueId, type`

#### Payload / parâmetros

```json
{
"number": "120363176602447147@g.us",
"type": "image", //audio, video, document
"caption": "Minha legenda em grupo",
"fileName": "algumacoisa.jpeg",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
➡️ “type”: image
, audio
, video
ou document
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: url do arquivo.
```

#### Descrição de campos observada

- ➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
- ➡️ “type”: image
- ➡️ “caption”: legenda.
- ➡️ “fileName”: nome do arquivo.
- ➡️ “ openTicket”:
- ➡️ “body”: url do arquivo.

#### Notas do artigo

🧩 Envia um arquivo a partir de uma URL para um grupo específico.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "120363176602447147@g.us",
"type": "image", //audio, video, document
"caption": "Minha legenda em grupo",
"fileName": "algumacoisa.jpeg",
"openTicket": "1",
"queueId": "44",
"body": "https://s3.typebot.io/public/workspaces/clozv34id002ljx0fpagmqor4/typebots/clozv9d7f0004l50go6cgxv4u/blocks/undv5w2a81os520srvrb4tp5?v=1701958989883"
}
➡️ “number”: ID do grupo, fica no mesmo local do telefone em um ticket comum.
➡️ “type”: image
, audio
, video
ou document
➡️ “caption”: legenda.
➡️ “fileName”: nome do arquivo.
➡️ “ openTicket”:
0
Não abre ticket
1
Ticket
– Atenção: para abrir ticket é obrigatório definir uma fila.
– ao abrir ticket a conversa irá para aguardando mesmo que já esteja em atendimento.
➡️ “body”: url do arquivo.
PHP

## Principal

### APIs

- URL helper: `https://help.resolv.chat/principal/apis/`
- Breadcrumb: `Principal > APIs`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

#### Notas do artigo

APIs
Comunicação Fácil entre Sistemas
Interface de Programação de Aplicações
API é uma forma de facilitar a comunicação entre diferentes sistemas, permitindo que eles compartilhem informações de forma rápida e eficiente.
✅ Nossa plataforma oferece diversas APIs que permitem integração com outras aplicações, possibilitando o envio de mensagens, início de fluxos, atualização de tags, consulta de status, gerenciamento de leads e muito mais.

## Tags

### Tags

- URL helper: `https://help.resolv.chat/principal/apis/tags/`
- Breadcrumb: `Principal > APIs > Tags`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

### API Obter Tags da Empresa

- URL helper: `https://help.resolv.chat/principal/apis/tags/api-obter-tags-da-empresa/`
- Breadcrumb: `Principal > APIs > Tags > API Obter Tags da Empresa`
- API/tipo: `Todas`
- Método(s): `GET`
- URL(s):
  - `https://api.resolv.chat/api/tags`
- Path(s):
  - `/api/tags`
- Campos detectados: `não detectado`

#### Payload / parâmetros

```json
// sem payload
➡️ sem payload
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/tags',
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
```

#### Descrição de campos observada

- ➡️ sem payload

#### Notas do artigo

🧩 Obter todas as Filas de uma Empresa .
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/tags
Método
GET
Autenticação
Bearer {seutokenaqui}
Payload
// sem payload
➡️ sem payload
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/tags',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## Tarefas

### Tarefas

- URL helper: `https://help.resolv.chat/principal/apis/tarefas/`
- Breadcrumb: `Principal > APIs > Tarefas`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

### API Criar Tarefa

- URL helper: `https://help.resolv.chat/principal/apis/tarefas/api-criar-tarefa/`
- Breadcrumb: `Principal > APIs > Tarefas > API Criar Tarefa`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/tasks/create`
- Path(s):
  - `/api/tasks/create`
- Campos detectados: `assignedTo, createdBy, description, dueDate, priority, title`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “ createdBy “: ID do atendente criador dessa tarefa. (*)
- ➡️ “ title ”: Título da Tarefa. (*)
- ➡️ “ description ”: Descrição da Tarefa.
- ➡️ “ priority ”: high, medium, low (padrão: medium).
- ➡️ “ assignedTo ”: ID do atendente a quem foi designada essa tarefa.
- ➡️ “ dueDate ”: Data de vencimento

#### Notas do artigo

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

### API Obter uma Tarefa

- URL helper: `https://help.resolv.chat/principal/apis/tarefas/api-obter-uma-tarefa/`
- Breadcrumb: `Principal > APIs > Tarefas > API Obter uma Tarefa`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

### API Obter Tarefas

- URL helper: `https://help.resolv.chat/principal/apis/tarefas/api-obter-tarefas/`
- Breadcrumb: `Principal > APIs > Tarefas > API Obter Tarefas`
- API/tipo: `Todas`
- Método(s): `GET`
- URL(s):
  - `https://api.resolv.chat/api/tasks/list?status=&priority=medium&userId=`
- Path(s):
  - `/api/tasks/list?status=&priority=medium&userId=`
- Campos detectados: `não detectado`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ sem payload, use query params na URL
- ➡️ status : pending
- ➡️ priority : high
- ➡️ userId : ID do usuário (encontra o criador, o designado, e o compartilhado com)

#### Notas do artigo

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
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),

### API Finalizar Tarefa

- URL helper: `https://help.resolv.chat/principal/apis/tarefas/api-finalizar-tarefa/`
- Breadcrumb: `Principal > APIs > Tarefas > API Finalizar Tarefa`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

## Ticket

### Ticket

- URL helper: `https://help.resolv.chat/principal/apis/ticket/`
- Breadcrumb: `Principal > APIs > Ticket`
- API/tipo: `não informado`
- Método(s): `não detectado`
- Campos detectados: `não detectado`

### API Criar Ticket

- URL helper: `https://help.resolv.chat/principal/apis/ticket/api-criar-ticket/`
- Breadcrumb: `Principal > APIs > Ticket > API Criar Ticket`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/tickets/createTicketAPI`
- Path(s):
  - `/api/tickets/createTicketAPI`
- Campos detectados: `contactId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “contatctId”: ID do contato cadastrado na plataforma.

#### Notas do artigo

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
"contactId": 9580
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);

### API Obter um Ticket

- URL helper: `https://help.resolv.chat/principal/apis/ticket/api-obter-um-ticket/`
- Breadcrumb: `Principal > APIs > Ticket > API Obter um Ticket`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/tickets/updateAPI`
- Path(s):
  - `/api/tickets/updateAPI`
- Campos detectados: `ticketId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “ticketId”: ID do Ticket.

#### Notas do artigo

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
"ticketId": "2003" // Informe o ID do Ticket
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão

### API Obter Tickets

- URL helper: `https://help.resolv.chat/principal/apis/ticket/api-obter-tickets/`
- Breadcrumb: `Principal > APIs > Ticket > API Obter Tickets`
- API/tipo: `Todas`
- Método(s): `GET`
- URL(s):
  - `https://api.resolv.chat/api/tickets/get`
- Path(s):
  - `/api/tickets/get`
- Campos detectados: `date, hasMore, pageNumber, queueIds, searchParam, status, tags, updatedAt, userId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “pageNumber”: número da página (cada página exibe uma média de 30-40 resultados). O payload de resposta "hasMore": true
- ➡️ “status”: filtra pelo Status do Ticket.
- ➡️ “userId”: ID do atendente.
- ➡️ “queueIds”: ID das Filas.
- ➡️ “tags”: ID das tags
- ➡️ “date”: data de criação do ticket.
- ➡️ “updatedAt”: data de atualização do ticket.
- ➡️ “searchParam”: deixar null

#### Notas do artigo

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

### API Obter Tickets do Contato

- URL helper: `https://help.resolv.chat/principal/apis/ticket/api-obter-tickets-do-contato/`
- Breadcrumb: `Principal > APIs > Ticket > API Obter Tickets do Contato`
- API/tipo: `Todas`
- Método(s): `GET`
- URL(s):
  - `https://api.resolv.chat/api/contacts/alltickets`
- Path(s):
  - `/api/contacts/alltickets`
- Campos detectados: `number`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).

#### Notas do artigo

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
"number":"5511956622626"
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);

### API Obter Protocolos de um Ticket

- URL helper: `https://help.resolv.chat/principal/apis/ticket/api-obter-protocolos-de-um-ticket/`
- Breadcrumb: `Principal > APIs > Ticket > API Obter Protocolos de um Ticket`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/tickets/getproto`
- Path(s):
  - `/api/tickets/getproto`
- Campos detectados: `ticketId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “ticketId”: ID do Ticket.

#### Notas do artigo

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
"ticketId": "2003" // Informe o ID do Ticket
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão

### API Atualizar Ticket

- URL helper: `https://help.resolv.chat/principal/apis/ticket/api-atualizar-ticket/`
- Breadcrumb: `Principal > APIs > Ticket > API Atualizar Ticket`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/tickets/updateAPI`
- Path(s):
  - `/api/tickets/updateAPI`
- Campos detectados: `customA, customB, queueId, status, ticketId, typebot_sessionId, userId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “ticketId”: ID do Ticket.
- ➡️ “status”: open
- ➡️ “userId”: ID do atendente ou null
- ➡️ “queueId”: ID da fila ou null
- ➡️ “typebot_sessionId”: ID do typebot.
- ➡️ “customA”: Informação Livre A.
- ➡️ “customB”: Informação Livre B.

#### Notas do artigo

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

### API Atualizar Tags

- URL helper: `https://help.resolv.chat/principal/apis/ticket/api-atualizar-tags/`
- Breadcrumb: `Principal > APIs > Ticket > API Atualizar Tags`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/tags/add`
- Path(s):
  - `/api/tags/add`
- Campos detectados: `id, tags, ticketId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “ticketId”: ID do Ticket.
- ➡️ “tags.id”: ID da Tag a ser adicionada ao ticket.

#### Notas do artigo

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

### API Encerrar Ticket

- URL helper: `https://help.resolv.chat/principal/apis/ticket/api-encerrar-ticket/`
- Breadcrumb: `Principal > APIs > Ticket > API Encerrar Ticket`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/messages/finish`
- Path(s):
  - `/api/messages/finish`
- Campos detectados: `ticketId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “ticketId”: ID do Ticket.

#### Notas do artigo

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
"ticketId": "1067"
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão

### API Encerrar Ticket em Massa

- URL helper: `https://help.resolv.chat/principal/apis/ticket/api-encerrar-ticket-em-massa/`
- Breadcrumb: `Principal > APIs > Ticket > API Encerrar Ticket em Massa`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/tickets/closestatus`
- Path(s):
  - `/api/tickets/closestatus`
- Campos detectados: `all, queueId, status`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “status”: status dos tickets a serem fechados.
- ➡️ “all”: define quais conexões terão os tickets filtrados encerrados.
- ➡️ “queueId”: ID da fila a ser encerrada. Deixe null

#### Notas do artigo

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

### API Encerrar Tickets por "Dias de Inatividade"

- URL helper: `https://help.resolv.chat/principal/apis/ticket/api-encerrar-tickets-por-dias-de-inatividade/`
- Breadcrumb: `Principal > APIs > Ticket > API Encerrar Tickets por "Dias de Inatividade"`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/tickets/closeforced`
  - `https://api.resolv.chat/api/tickets/closeforcedAll`
- Path(s):
  - `/api/tickets/closeforced`
  - `/api/tickets/closeforcedAll`
- Campos detectados: `days`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “days”: quantidade de dias sem atividade

#### Notas do artigo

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
"days":10
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão

### API Transferir Tickets para uma Fila

- URL helper: `https://help.resolv.chat/principal/apis/ticket/api-transferir-tickets-para-uma-fila/`
- Breadcrumb: `Principal > APIs > Ticket > API Transferir Tickets para uma Fila`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/tickets/changequeue`
- Path(s):
  - `/api/tickets/changequeue`
- Campos detectados: `NEW_queueId`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “NEW_queueId”: ID da fila a ser transferidos os tickets abertos.

#### Notas do artigo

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
"NEW_queueId":94
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

### API Transferir Tickets entre Conexões

- URL helper: `https://help.resolv.chat/principal/apis/ticket/api-transferir-tickets-entre-conexoes/`
- Breadcrumb: `Principal > APIs > Ticket > API Transferir Tickets entre Conexões`
- API/tipo: `Todas`
- Método(s): `POST`
- URL(s):
  - `https://api.resolv.chat/api/tickets/changeconnection`
- Path(s):
  - `/api/tickets/changeconnection`
- Campos detectados: `NEW_connectionId, OLD_connectionId, errors, failed, migrated, skipped, total`

#### Payload / parâmetros

```json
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
```

#### Descrição de campos observada

- ➡️ “OLD_connectionId”: ID da conexão que irá transferir seus tickets
- ➡️ “NEW_connectionId”: ID da conexão que recebe a transferência dos tickets

#### Retorno / resposta observada

```text
Retorno de API (Payload de Resposta)
Exemplo de retorno de transferência de tickets entre conexões:
{
"total": 1,
"migrated": 0,
"skipped": 1,
"failed": 0,
"errors": []
}
```

#### Notas do artigo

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
"OLD_connectionId":158,
"NEW_connectionId":159
}',
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
