# 04 — Configurações de sistema, integrações e módulos auxiliares

## 1. Settings

**Rota:** `/settings`  
**Menu:** Settings

### Finalidade

Centro de configuração global da empresa. É a tela mais ampla e sensível observada. Controla comportamento de avaliações, horários, grupos, chamadas, bots, permissões de operadores, mensagens sistêmicas, sons, transferências, contatos, storage, webhooks internos e 2FA.

## 1.1 Ratings

Campos/opções observadas:

- `Send Ratings` — valor observado `No`.
- `Rating Required?` — `No`.
- `External Rating?` — `No`.
- `External Rating URL` (`ratingurl`).
- `Wait Time to Receive Rating` — observado `2 Minutes`.

Utilidade:

- Define se o sistema deve solicitar avaliação/NPS ao finalizar atendimento.
- Rating externo permite enviar cliente para URL fora da plataforma.

## 1.2 Business Hours Management

Campos/opções:

- `Business Hours Management` — observado `Disabled`.
- `Open Tickets Outside Business Hours?` — observado `No`.

Utilidade:

- Controla atendimento fora de horário comercial.
- Pode bloquear/permitir abertura de tickets fora do expediente.

## 1.3 Group Management

Campos/opções:

- `Ignore Group Messages` — observado `Deactivated`.
- `Actions in Group? [Accept, Transfer, Close]` — observado `Yes`.

Utilidade:

- Controla comportamento para grupos WhatsApp.
- Define se operadores podem aceitar/transferir/fechar tickets de grupos.

## 1.4 Call Management

Campos/opções:

- `Accept Call` — observado `Accept`.
- `Call Refusal Message` (`callTEXT`).

Utilidade:

- Define se chamadas serão aceitas e qual mensagem enviar quando recusar.

## 1.5 Bot Settings

Campos/opções observadas:

- `Type Chatbot` — `List Buttons`.
- `Bot Repetitions` — `Infinite`.
- `BOT Language` — `Portuguese`.

Utilidade:

- Define apresentação/interação do bot.
- Repetições infinitas podem manter usuário preso no bot; usar com cuidado.

## 1.6 Permissions and Viewing

Campos/opções observadas:

- `Operator Views Closed Tickets? [DEPRECATED - WILL BE REMOVED SOON]` — `No`.
- `Operator Views History? [NEW]` — `Yes`.
- `Operator Imports / Exports Contacts?` — `No`.
- `Operator Views Groups?` — `Yes`.
- `Operator Views Global Notifications?` — `No`.
- `Operator Views Previews?` — `Yes`.
- `Change Tab on Accept Ticket?` — `Yes`.
- `Operator Can Choose to SEND Signature?` — `No`.
- `Operator Chooses Connection?` — `No`.
- `Operator Starts Internal Chat?` — `Yes`.
- `Operator Accesses All Services in the Sector?` — `Yes`.
- `Operator Can Spy on Conversation? (Eye Icon)` — `Yes`.
- `Operator Greeting Message?` — `No`.
- `Greeting Text`.
- `Farewell Message per Operator` — `No`.

Utilidade:

- Controla limites do operador comum.
- `Spy on Conversation` é sensível: permite monitorar conversa sem assumir ticket.
- Import/export de contatos deve ser limitado por LGPD/PII.

## 1.7 System Settings / Messages

Campos/opções observadas:

- `Password Recovery Mode` — `Only E-Mail`.
- `Service Randomization Mode` — `Online Users Only`.
- `Audio Refusal Message` (`cantaudioTEXT`).
- `Forced Exit Message` (`quitTEXT`).
- `Forwarding Message` (`movingTEXT`).
- `External Notification Message` (`notifyTEXT`).
- `Lost Message Recovery Text` (`lostTEXT`).
- `Mark As Read On Reply` — `On Reply`.
- `Ignore Contact Validation?` — `No`.
- `[Show All] Enabled?` — `Enabled`.
- `Block Audio from All Contacts?` — `No`.
- `Internal Comment Button Available?` — `Yes`.
- `Number of Messages on Opening a Conversation` — `16`.
- `Generic Signature` (`signTEXT`).
- `Greeting Message for single queue?` — `Yes`.
- `Show Position in Queue?` — `Yes`.
- `Queue Position Message` (`sendQueuePositionTEXT`).
- `Concatenation in Flowbuilder?` — `No`.
- `Concatenation Time` — `2 seconds`.

Utilidade:

- Define textos automáticos e comportamento de leitura/áudio/fila.
- `Queue Position Message` afeta experiência de espera.
- `Concatenation in Flowbuilder` agrupa mensagens antes de processar flow.

## 1.8 Sounds and Notifications

Campos/opções:

- `Notification Sound for Chats` — `Default Notification`.
- `Notification Sound for Groups` — `Notification 1`.
- `Notification Sound for Transfers` — `Deactivated`.
- `Network Instability Notification Modal?` — `Yes`.

## 1.9 Transfers

Campos/opções:

- `Transfer Mode` — `With History`.
- `Transfer Message?` — `Yes`.
- `Transfer Message` (`transferTEXT`).

Utilidade:

- Define se transferências carregam histórico e se avisam o cliente.

## 1.10 Client Wallets / Portfolio

Campos/opções:

- `Client Portfolio` — `No`.
- `Operator Can Change Wallets?` — `No`.
- `Operator Can Start Chats with Leads Without an Assigned Wallet?` — `No`.

Utilidade:

- Regras de carteira/carteira de clientes.
- Importante para times comerciais e privacidade de carteira.

## 1.11 Logs and Monitoring

Campos/opções:

- `Show HUB Logs?` — `Yes`.
- `Log Service Action Logs?` — `Yes`.

Utilidade:

- Habilita rastreabilidade. Deve permanecer ativo em ambientes reais.

## 1.12 Contacts — Extra Fields

Campo:

- `Additional Contact Fields (JSON)` (`contactDEFAULT`).

Utilidade:

- Define campos customizados globais para contatos.
- Deve ser JSON válido e versionado com cuidado.

## 1.13 Remote File Storage

Campos:

- `R2 URL` (`r2URL`).
- `MINIO URL / S3 CUSTOM API URL` (`s3URL`).
- `Bucket Name` (`s3NAME`).
- `S3 KEY` (`s3KEY`).
- `S3 SECRET` (`s3SECRET`).

Utilidade:

- Configura storage remoto para mídia/arquivos.

Cuidados:

- `S3 KEY` e `S3 SECRET` são segredos.
- Testar permissões mínimas no bucket.

## 1.14 Birthday Message

Campo:

- `Birthday Message (sent every day at 10 AM)` (`niverTEXT`).

Utilidade:

- Mensagem automática de aniversário para contatos.

Cuidados:

- Pode disparar mensagens reais diariamente se habilitado.

## 1.15 Webhooks | Events internos

Campos:

- `Internal Message Events` (`wbwhisperURL`).
- `User Events` (`wbuserURL`).
- `TAG Events` (`wbtagURL`).
- `CRM Events` (`wbcrmURL`).

Utilidade:

- URLs internas/globais para eventos específicos.
- Diferente da tela `Webhooks | Triggers`, aqui parecem ser webhooks globais de sistema.

## 1.16 Two-Factor Authentication (2FA)

Campo/opção:

- `Enable 2FA for company`.
- Texto: `When enabled, users can set up two-factor authentication`.

Utilidade:

- Habilita 2FA corporativo.

Recomendação:

- Ativar em produção, após testar onboarding/recovery de usuários.

## 2. Integrations

**Rota:** `/thirdpart`  
**Menu:** Integrations

### Finalidade

Configurar integrações globais e tokens.

### Campos observados

#### AI OPEN.AI

- `OpenAI Token` (`openaitoken`).
- `OpenAI Model` (`openaimodel`).
- `OpenAI Language` (`openailang`).

#### OMNICHANNEL

- `Integration Token` (`notificameHub`).

### Cuidados

- Tokens são segredos e não devem aparecer em documentação/prints/logs.
- Token OpenAI é usado pelo GPT Analyzer e prompts/filas com IA.

## 3. Finance

**Rota:** `/financeiro`  
**Menu:** Finance

### Finalidade

Plano atual, limites contratados e faturas.

### Dados observados

- `PLANO ATUAL`: admin.
- `VALOR MENSAL`: R$ 1,00.
- Botão `MUDAR DE PLANO`.
- Recursos:
  - Usuários: 15.
  - Conexões: 10.
  - Filas: 99.
  - Campanhas: Sim.
- Fatura:
  - `Fatura #15 admin`.
  - Status `Em Aberto`.
  - Vencimento `10/12/2030`.
  - Valor `R$ 1,00`.
  - Botão `PAGAR AGORA`.

### Cuidados

- `MUDAR DE PLANO` e `PAGAR AGORA` são ações financeiras; não testar sem autorização específica.

## 4. Ratings

**Rota:** `/ratings`

### Finalidade

Gerenciar modelos de avaliação/NPS.

### Tela observada

- Busca `Search...`.
- Botão `ADD`.
- Tabela com `Name` e `Action`.
- Estado: `[NPS] (0)`.

## 5. Ratings Report

**Rota:** `/ratings/report`

### Finalidade

Relatório de respostas de avaliações.

### Elementos observados

- Botão `EXPORTAR CSV`.
- Métricas:
  - `TOTAL DE RESPOSTAS`.
  - `NOTA MÉDIA`.
  - `OPÇÃO MAIS COMUM`.
  - `PERÍODO`.
- Filtros:
  - De / Até.
  - Buscar cliente ou operador.
  - Modelo.
  - Operador.
  - Fila.
- Tabela:
  - Data.
  - Cliente.
  - Operador.
  - Fila.
  - Modelo.
  - Opção.
  - Nota.
  - Ações.

## 6. Pixel Logs (META)

**Rota:** `/pixel-logs`

### Finalidade

Ver logs de eventos enviados ao Meta Pixel.

### Elementos observados

- Busca `Search`.
- Cards `Pixel Log #...`.
- Cada log mostra:
  - telefone/contato.
  - evento, ex.: `Lead`.
  - `TICKET ID`.
  - `TAG ID`.
  - `FACEBOOK RESPONSE` com `events_received`, `fbtrace_id`, mensagens.

### Utilidade

- Debug de conversões Meta Pixel associadas a tags/tickets.

### Cuidados

- Contém telefone e dados de rastreamento; tratar como PII.

## 7. Link Management

**Rota:** `/short-links`

### Finalidade

Criar links rastreáveis para WhatsApp com integração Meta Pixel.

### Tela principal

- Busca `Search links...`.
- Botão `NEW LINK`.
- Tabela:
  - `Name`.
  - `Short Link`.
  - `Phone`.
  - `Clicks`.
  - `Status`.
  - `Created at`.
  - `Actions`.

### Formulário New Link observado acidentalmente em modal

Campos:

- `Link Name *` — nome interno.
- `WhatsApp Number *` — formato: país + DDD + número.
- `Message (Optional)` — mensagem pré-preenchida.
- `Pixel ID` — Meta Pixel ID.
- `Pixel Access Token` — token Meta.
- `Link Active` — checkbox.

Texto de funcionamento observado:

1. Link é clicado e gera código único `#ref_XXXXXX`.
2. Mensagem vai para WhatsApp com o código.
3. Cliente responde e o sistema detecta o código.
4. Se houver FBC da Meta, envia evento `Lead` automaticamente.

### Cuidados

- Link pode gerar entrada real de leads.
- Pixel Access Token é segredo.

## 8. Announcements

**Rota:** `/announcements`

### Finalidade

Criar comunicados globais para usuários.

### Tela principal

- Busca `Search`.
- Botão `NEW ANNOUNCEMENT`.
- Tabela:
  - Title.
  - Priority.
  - Scope.
  - Visibility.
  - File.
  - Status.
  - Actions.

### Formulário New Announcement observado

Campos/opções:

- `Title`.
- `Content`.
- `Status` — `Active`.
- `Priority` — `Low`.
- `Visibility` — `Everyone`.
- `YouTube URL (optional)`.
- `ATTACH FILE`.

Ações:

- `CANCEL`.
- `ADD`.

## 9. Announcement History

**Rota:** `/announcement-history`

### Finalidade

Histórico de comunicados recebidos/exibidos.

Estado observado:

- `No announcements found`.

## 10. Messages Backup

**Rota:** `/messages-backup`

### Finalidade

Gerar backup de mensagens por ticket.

### Texto observado

> Generates a ZIP file containing one CSV per ticket with all messages from your company. The process runs in the background. Completed backups are available for download for 24 hours.

### Elementos observados

- Botão `GENERATE BACKUP`.
- Tabela:
  - ID.
  - Status.
  - Progress.
  - Size.
  - Created.
  - Completed.
  - Expires.
  - Actions.
- Estado: `No backups generated yet.`

### Cuidados

- Backup contém mensagens e PII. Guardar com segurança e prazo curto.

## 11. File Manager

Detalhado também em `03-automacoes-crm-kanban.md`.

Uso provável: arquivos reutilizados por bots/flows.

## 12. Help Center

**Rota:** `/helps`

Estado observado: página sem conteúdo visível no momento da inspeção.

Funcionamento inferido: base/central de ajuda para artigos internos ou públicos.
