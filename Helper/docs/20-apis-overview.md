# 20 — APIs Resolv Chat — documentação detalhada

Total de documentos na aba APIs: **128**.

## Como ler

- Cada item abaixo vem da central `help.resolv.chat/principal/apis/`.
- `Método`, `URL`, `payload` e `campos` são extraídos automaticamente do conteúdo; quando ausentes, consulte o texto integral do artigo logo abaixo.
- Headers comuns observados: `Content-Type: application/json` e `Authorization: Bearer ***`.

## Seções

- [* Conteúdos sobre APIs](apis/conteudos-sobre-apis.md) — 6 docs
- [* Pré-Requisitos APIs](apis/pre-requisitos-apis.md) — 1 docs
- [API WhatsMeow v1 – Depreciada](apis/api-whatsmeow-v1-depreciada.md) — 4 docs
- [Botões no WhatsApp](apis/botoes-no-whatsapp.md) — 13 docs
- [CRM](apis/crm.md) — 9 docs
- [Conexões](apis/conexoes.md) — 5 docs
- [Contatos](apis/contatos.md) — 9 docs
- [Equipe](apis/equipe.md) — 3 docs
- [Extras](apis/extras.md) — 6 docs
- [FAQ API](apis/faq-api.md) — 1 docs
- [Filas](apis/filas.md) — 2 docs
- [Geral](apis/geral.md) — 1 docs
- [Mensagem](apis/mensagem.md) — 27 docs
- [Mídias](apis/midias.md) — 21 docs
- [Tags](apis/tags.md) — 2 docs
- [Tarefas](apis/tarefas.md) — 5 docs
- [Ticket](apis/ticket.md) — 13 docs

## Índice de endpoints/artigos

| Seção | Artigo | Método | URLs/paths detectados | Arquivo |
|---|---|---|---|---|
| * Conteúdos sobre APIs | * Conteúdos sobre APIs | — | — | `docs/apis/conteudos-sobre-apis.md` |
| * Conteúdos sobre APIs | Mapa de API | — | — | `docs/apis/conteudos-sobre-apis.md` |
| * Conteúdos sobre APIs | API x Webhook | POST | — | `docs/apis/conteudos-sobre-apis.md` |
| * Conteúdos sobre APIs | Estrutura de API | GET, POST, PUT, DELETE | /api/messages/send, /api/whatsapp-status | `docs/apis/conteudos-sobre-apis.md` |
| * Conteúdos sobre APIs | Bibliotecas | — | — | `docs/apis/conteudos-sobre-apis.md` |
| * Conteúdos sobre APIs | Retornos de API | — | — | `docs/apis/conteudos-sobre-apis.md` |
| * Pré-Requisitos APIs | * Pré-Requisitos APIs | — | — | `docs/apis/pre-requisitos-apis.md` |
| API WhatsMeow v1 – Depreciada | API WhatsMeow v1 – Depreciada | — | — | `docs/apis/api-whatsmeow-v1-depreciada.md` |
| API WhatsMeow v1 – Depreciada | API Mensagem de Texto | POST | https://api.resolv.chat/api/messages/whatsmeow/sendText | `docs/apis/api-whatsmeow-v1-depreciada.md` |
| API WhatsMeow v1 – Depreciada | API Enviar Imagem Base64 | POST | https://api.resolv.chat/api/messages/whatsmeow/sendImage64 | `docs/apis/api-whatsmeow-v1-depreciada.md` |
| API WhatsMeow v1 – Depreciada | API Enviar Áudio Base64 | POST | https://api.resolv.chat/api/messages/whatsmeow/sendAudio64 | `docs/apis/api-whatsmeow-v1-depreciada.md` |
| Botões no WhatsApp | Botões no WhatsApp | — | — | `docs/apis/botoes-no-whatsapp.md` |
| Botões no WhatsApp | * Pré-Requisitos Botões | — | — | `docs/apis/botoes-no-whatsapp.md` |
| Botões no WhatsApp | API Botão Carrossel | POST | https://api.resolv.chat/api/messages/whatsmeow/sendCarousel | `docs/apis/botoes-no-whatsapp.md` |
| Botões no WhatsApp | API Botão Copia e Cola | POST | https://api.resolv.chat/api/messages/sendCopyPaste | `docs/apis/botoes-no-whatsapp.md` |
| Botões no WhatsApp | API Botão Copia e Cola | POST | https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO | `docs/apis/botoes-no-whatsapp.md` |
| Botões no WhatsApp | API Botão URL | POST | https://api.resolv.chat/api/messages/sendURLBTN | `docs/apis/botoes-no-whatsapp.md` |
| Botões no WhatsApp | API Botão URL | POST | https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO | `docs/apis/botoes-no-whatsapp.md` |
| Botões no WhatsApp | API Oficial Botão URL | POST | https://api.resolv.chat/api/messages/sendCTAURL | `docs/apis/botoes-no-whatsapp.md` |
| Botões no WhatsApp | API Botão Quick Reply | POST | https://api.resolv.chat/api/messages/sendBTN2 | `docs/apis/botoes-no-whatsapp.md` |
| Botões no WhatsApp | API Botão Quick Reply | POST | https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO | `docs/apis/botoes-no-whatsapp.md` |
| Botões no WhatsApp | API Oficial Botão Quick Reply | POST | https://api.resolv.chat/api/messages/sendInteractive | `docs/apis/botoes-no-whatsapp.md` |
| Botões no WhatsApp | API Botão Ligação | POST | https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO | `docs/apis/botoes-no-whatsapp.md` |
| Botões no WhatsApp | API Botão Pix | POST | https://api.resolv.chat/api/messages/whatsmeow/sendButtonsPRO | `docs/apis/botoes-no-whatsapp.md` |
| CRM | CRM | — | — | `docs/apis/crm.md` |
| CRM | API Criar Oportunidade | POST | https://api.resolv.chat/api/oportunidade | `docs/apis/crm.md` |
| CRM | API Atualizar Oportunidade | PUT | https://api.resolv.chat/api/oportunidade | `docs/apis/crm.md` |
| CRM | API Deletar Oportunidade | DELETE | https://api.resolv.chat/api/oportunidade | `docs/apis/crm.md` |
| CRM | API Criar Produto | POST | https://api.resolv.chat/api/products/ | `docs/apis/crm.md` |
| CRM | API Obter Produtos | GET | https://api.resolv.chat/products/list | `docs/apis/crm.md` |
| CRM | API Obter Produto por ID | GET | https://api.resolv.chat/products/details | `docs/apis/crm.md` |
| CRM | API Atualizar Produto | PUT | https://api.resolv.chat/api/products | `docs/apis/crm.md` |
| CRM | API Deletar Produto | DELETE | https://api.resolv.chat/api/products | `docs/apis/crm.md` |
| Conexões | Conexões | — | — | `docs/apis/conexoes.md` |
| Conexões | API Criar Conexão | POST | https://api.resolv.chat/api/nova-conexao | `docs/apis/conexoes.md` |
| Conexões | API Obter QR Code | POST | https://api.resolv.chat/api/whatsappqrcodepro | `docs/apis/conexoes.md` |
| Conexões | API Status das Conexões | POST | https://api.resolv.chat/api/whatsapp-status | `docs/apis/conexoes.md` |
| Conexões | API Reiniciar Conexões | POST | https://api.resolv.chat/api/whatsapp-restart, https://api.resolv.chat/api/whatsapp-restart/ | `docs/apis/conexoes.md` |
| Contatos | Contatos | — | — | `docs/apis/contatos.md` |
| Contatos | API Criar Contato | POST | https://api.resolv.chat/api/contacts | `docs/apis/contatos.md` |
| Contatos | API Criar Contato (com validação) | POST | https://api.resolv.chat/api/contactswv | `docs/apis/contatos.md` |
| Contatos | API Validar Contato | POST | https://api.resolv.chat/api/isValid | `docs/apis/contatos.md` |
| Contatos | Obter um Contato | GET | https://api.resolv.chat/api/contacts/single | `docs/apis/contatos.md` |
| Contatos | API Obter Contatos | GET | https://api.resolv.chat/api/contacts/all | `docs/apis/contatos.md` |
| Contatos | API Obter Contatos por Tag | GET | https://api.resolv.chat/api/contacts/findbytag | `docs/apis/contatos.md` |
| Contatos | API Atualizar Contato | POST | https://api.resolv.chat/api/contact/update | `docs/apis/contatos.md` |
| Contatos | API Deletar TODOS os Contatos | DELETE | https://api.resolv.chat/contacts-delete | `docs/apis/contatos.md` |
| Equipe | Equipe | — | — | `docs/apis/equipe.md` |
| Equipe | API Obter Usuários da Empresa | GET | https://api.resolv.chat/api/company/users | `docs/apis/equipe.md` |
| Equipe | API Transferir Carteira de Clientes | POST | https://api.resolv.chat/api/contacts/changecarteira | `docs/apis/equipe.md` |
| Extras | Extras | — | — | `docs/apis/extras.md` |
| Extras | API Enviar Status de Texto | POST | https://api.resolv.chat/api/messages/whatsmeow/sendTextStatus | `docs/apis/extras.md` |
| Extras | API Enviar Status de Imagem | POST | https://api.resolv.chat/api/messages/whatsmeow/sendImageStatus | `docs/apis/extras.md` |
| Extras | API Enviar Status de Vídeo | POST | https://api.resolv.chat/api/messages/whatsmeow/sendVideoStatus | `docs/apis/extras.md` |
| Extras | API Horário de Expediente | POST | https://api.resolv.chat/api/queue | `docs/apis/extras.md` |
| Extras | API Ligação (Somente Chamar) | POST | https://api.resolv.chat/api/messages/callOffer | `docs/apis/extras.md` |
| FAQ API | FAQ API | GET, POST, PUT, DELETE | /api/tickets/updateAPI | `docs/apis/faq-api.md` |
| Filas | Filas | — | — | `docs/apis/filas.md` |
| Filas | API Obter Filas da Empresa | GET | https://api.resolv.chat/api/company/queues | `docs/apis/filas.md` |
| Geral | APIs | — | — | `docs/apis/geral.md` |
| Mensagem | Mensagem | — | — | `docs/apis/mensagem.md` |
| Mensagem | API Digitando… | POST | https://api.resolv.chat/api/messages/isTyping | `docs/apis/mensagem.md` |
| Mensagem | API Digitando…. | POST | https://api.resolv.chat/api/messages/whatsmeow/sendComposingPRO | `docs/apis/mensagem.md` |
| Mensagem | API Gravando… | POST | https://api.resolv.chat/api/messages/isRecording | `docs/apis/mensagem.md` |
| Mensagem | API Gravando…. | POST | https://api.resolv.chat/api/messages/whatsmeow/sendComposingPRO | `docs/apis/mensagem.md` |
| Mensagem | API Mensagem de Texto | POST | https://api.resolv.chat/api/messages/send | `docs/apis/mensagem.md` |
| Mensagem | API Mensagem de Texto via LID | POST | https://api.resolv.chat/api/messages/whatsmeow/sendTextPROLid | `docs/apis/mensagem.md` |
| Mensagem | API Web Mensagem de Texto | POST | https://api.resolv.chat/api/webchat/messages/send | `docs/apis/mensagem.md` |
| Mensagem | API Oficial Mensagem | POST | https://api.resolv.chat/api/messages/sendOfficialData | `docs/apis/mensagem.md` |
| Mensagem | API Oficial Mensagem Template | POST | https://api.resolv.chat/api/messages/sendMetaCustom | `docs/apis/mensagem.md` |
| Mensagem | API Oficial Mensagem Template sem variável | POST | https://api.resolv.chat/api/messages/sendMetaCustom | `docs/apis/mensagem.md` |
| Mensagem | API Oficial Template sem variável (Hub) | POST | https://api.resolv.chat/api/messages/sendOfficial | `docs/apis/mensagem.md` |
| Mensagem | API Oficial Template com variável (Hub) | POST | https://api.resolv.chat/api/messages/sendOfficial | `docs/apis/mensagem.md` |
| Mensagem | API Oficial Template Customizado (Hub) | POST | https://api.resolv.chat/api/messages/sendOfficialCustom | `docs/apis/mensagem.md` |
| Mensagem | API Mensagem Interna | POST | https://api.resolv.chat/api/messages/internal/send | `docs/apis/mensagem.md` |
| Mensagem | API Mensagem para Grupos | POST | https://api.resolv.chat/api/messages/sendGroup | `docs/apis/mensagem.md` |
| Mensagem | API Mensagem para Grupos | POST | https://api.resolv.chat/api/messages/whatsmeow/sendTextGroupPRO | `docs/apis/mensagem.md` |
| Mensagem | API Mensagem de Lista | POST | https://api.resolv.chat/api/messages/sendList | `docs/apis/mensagem.md` |
| Mensagem | API Mensagem de Lista | POST | https://api.resolv.chat/api/messages/whatsmeow/sendListPRO | `docs/apis/mensagem.md` |
| Mensagem | API Oficial Mensagem de Lista | POST | https://api.resolv.chat/api/messages/sendInteractive | `docs/apis/mensagem.md` |
| Mensagem | API Mensagem via Flowbuilder | POST | https://api.resolv.chat/api/messages/flowbuilderStart | `docs/apis/mensagem.md` |
| Mensagem | API Mensagem via Typebot | POST | https://api.resolv.chat/api/messages/typebotStart | `docs/apis/mensagem.md` |
| Mensagem | API Criar Agendamento | POST | https://api.resolv.chat/api/schedules | `docs/apis/mensagem.md` |
| Mensagem | API Deletar Agendamento | POST | https://api.resolv.chat/api/schedules/delete | `docs/apis/mensagem.md` |
| Mensagem | API Enviar Contato | POST | https://api.resolv.chat/api/messages/sendContact | `docs/apis/mensagem.md` |
| Mensagem | API Obter Mensagens por Protocolo | GET | https://api.resolv.chat/api/tickets/messages/6126, https://api.resolv.chat/api/tickets/messages/{protocol} | `docs/apis/mensagem.md` |
| Mensagem | API Obter Mensagens Template Meta | GET | https://api.resolv.chat/api/whatsapptemplates | `docs/apis/mensagem.md` |
| Mídias | Mídias | — | — | `docs/apis/midias.md` |
| Mídias | API Enviar Imagem por URL | POST | https://api.resolv.chat/api/messages/sendURLImage | `docs/apis/midias.md` |
| Mídias | API Enviar Imagem por URL | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO | `docs/apis/midias.md` |
| Mídias | API Oficial Enviar Imagem por URL | POST | https://api.resolv.chat/api/messages/official/sendMediaByURL | `docs/apis/midias.md` |
| Mídias | API Enviar Áudio por URL | POST | https://api.resolv.chat/api/messages/sendURLAudio | `docs/apis/midias.md` |
| Mídias | API Enviar Áudio por URL | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO | `docs/apis/midias.md` |
| Mídias | API Oficial Enviar Áudio por URL | POST | https://api.resolv.chat/api/messages/official/sendMediaByURL | `docs/apis/midias.md` |
| Mídias | API Enviar Áudio Base64 | POST | https://api.resolv.chat/api/messages/whatsmeow/sendBase64AudioWhatsmeowPRO | `docs/apis/midias.md` |
| Mídias | API Enviar Vídeo por URL | POST | https://api.resolv.chat/api/messages/sendURLVideo | `docs/apis/midias.md` |
| Mídias | API Enviar Vídeo por URL | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO | `docs/apis/midias.md` |
| Mídias | API Oficial Enviar Vídeo por URL | POST | https://api.resolv.chat/api/messages/official/sendMediaByURL | `docs/apis/midias.md` |
| Mídias | API Enviar Documento por URL | POST | https://api.resolv.chat/api/messages/sendURLDocument | `docs/apis/midias.md` |
| Mídias | API Enviar Documento por URL | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowPRO | `docs/apis/midias.md` |
| Mídias | API Oficial Enviar Documento por URL | POST | https://api.resolv.chat/api/messages/official/sendMediaByURL | `docs/apis/midias.md` |
| Mídias | API Enviar Arquivos | POST | https://api.resolv.chat/api/messages/send | `docs/apis/midias.md` |
| Mídias | API Web Enviar Arquivos | POST | https://api.resolv.chat/api/webchat/messages/send | `docs/apis/midias.md` |
| Mídias | API Enviar Imagem por URL para Grupos | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO | `docs/apis/midias.md` |
| Mídias | API Enviar Áudio por URL para Grupos | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO | `docs/apis/midias.md` |
| Mídias | API Enviar Vídeo por URL para Grupos | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO | `docs/apis/midias.md` |
| Mídias | API Enviar Documento por URL para Grupos | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO | `docs/apis/midias.md` |
| Mídias | API Enviar Arquivos por URL para Grupos | POST | https://api.resolv.chat/api/messages/whatsmeow/sendUrlFilesWhatsmeowGroupPRO | `docs/apis/midias.md` |
| Tags | Tags | — | — | `docs/apis/tags.md` |
| Tags | API Obter Tags da Empresa | GET | https://api.resolv.chat/api/tags | `docs/apis/tags.md` |
| Tarefas | Tarefas | — | — | `docs/apis/tarefas.md` |
| Tarefas | API Criar Tarefa | POST | https://api.resolv.chat/api/tasks/create | `docs/apis/tarefas.md` |
| Tarefas | API Obter uma Tarefa | — | — | `docs/apis/tarefas.md` |
| Tarefas | API Obter Tarefas | GET | https://api.resolv.chat/api/tasks/list?status=&priority=medium&userId= | `docs/apis/tarefas.md` |
| Tarefas | API Finalizar Tarefa | — | — | `docs/apis/tarefas.md` |
| Ticket | Ticket | — | — | `docs/apis/ticket.md` |
| Ticket | API Criar Ticket | POST | https://api.resolv.chat/api/tickets/createTicketAPI | `docs/apis/ticket.md` |
| Ticket | API Obter um Ticket | POST | https://api.resolv.chat/api/tickets/updateAPI | `docs/apis/ticket.md` |
| Ticket | API Obter Tickets | GET | https://api.resolv.chat/api/tickets/get | `docs/apis/ticket.md` |
| Ticket | API Obter Tickets do Contato | GET | https://api.resolv.chat/api/contacts/alltickets | `docs/apis/ticket.md` |
| Ticket | API Obter Protocolos de um Ticket | POST | https://api.resolv.chat/api/tickets/getproto | `docs/apis/ticket.md` |
| Ticket | API Atualizar Ticket | POST | https://api.resolv.chat/api/tickets/updateAPI | `docs/apis/ticket.md` |
| Ticket | API Atualizar Tags | POST | https://api.resolv.chat/api/tags/add | `docs/apis/ticket.md` |
| Ticket | API Encerrar Ticket | POST | https://api.resolv.chat/api/messages/finish | `docs/apis/ticket.md` |
| Ticket | API Encerrar Ticket em Massa | POST | https://api.resolv.chat/api/tickets/closestatus | `docs/apis/ticket.md` |
| Ticket | API Encerrar Tickets por "Dias de Inatividade" | POST | https://api.resolv.chat/api/tickets/closeforced, https://api.resolv.chat/api/tickets/closeforcedAll | `docs/apis/ticket.md` |
| Ticket | API Transferir Tickets para uma Fila | POST | https://api.resolv.chat/api/tickets/changequeue | `docs/apis/ticket.md` |
| Ticket | API Transferir Tickets entre Conexões | POST | https://api.resolv.chat/api/tickets/changeconnection | `docs/apis/ticket.md` |