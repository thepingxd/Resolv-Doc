# 02 — Filas, conexões, usuários, categorias e auditoria

## 1. Queues & Chatbot

**Rota:** `/queues`  
**Menu:** Queues & Chatbot

### Finalidade

Configurar filas/setores de atendimento e suas regras de bot, roteamento, automação, mensagens, integrações e operadores.

### Tela principal observada

- Filtro `Category` com opção `All categories`.
- Busca `Search queues...`.
- Botão `ADD QUEUE`.
- Filas existentes observadas:
  - `Atendimento IA` — ID `#131`, `Prompt GPT`, prioridade alta `(1)`, sem greeting message.
  - `Entrada` — ID `#88`, `FlowBuilder`, prioridade alta `(1)`, sem greeting message.
  - `Victor` — ID `#129`, prioridade alta `(1)`, sem greeting message.

### Formulário Add Queue observado

Abas:

- `General`
- `Messages`
- `Schedules`
- `Integrations`

Campos e opções observados na aba inicial:

#### General

- `Name` — nome da fila.
- `BOT Sorting` / `prioridade` — ordem/prioridade de bot/fila.
- `Color` — cor visual da fila.
- `Category` — categoria de fila.
- `Agent Rotation` (`ativarRoteador`) — ativa roteador/rodízio de agentes.
- `Notify Operator on WhatsApp` (`ativarRoteadorNoti`) — notifica operador no WhatsApp.
- `External ChatBot` (`isChatbot`) — habilita chatbot externo.
- `Enable Audio Transcription` (`isTranscribe`) — transcrição de áudio.
- `Closing Reason Required` (`isNPS` no DOM observado; label sugere obrigatoriedade de motivo/avaliação no encerramento).
- `Escalation Time` / `tempoRoteador` — tempo para escalonamento/roteamento.
- `Move` — provável fila/ação de movimentação após tempo.
- `Webhook URL` (`webhookQueueURL`) — endpoint associado à fila.
- `Cover File` — arquivo/capa/anexo da fila.
- `Prompt OPEN.AI (ChatGPT)` — prompt GPT associado.
- `Automation Flows` — FlowBuilder associado.
- `Chatbot Options` — opções do chatbot.

Ações:

- `ADD`
- `CANCEL`

### Funcionamento inferido

- Fila é o ponto onde convergem operador, bot, prompt, flow, roteamento e integração externa.
- Se `Agent Rotation` estiver ativo, tickets podem ser distribuídos entre usuários elegíveis.
- `Notify Operator on WhatsApp` pode gerar notificação externa para operador.
- `Webhook URL` permite acionar sistemas externos por eventos da fila.
- `Automation Flows` vincula fluxo nativo de bot/atendimento.

### Cuidados

- Alterar fila existente muda roteamento de tickets reais.
- `Webhook URL` pode enviar payload com PII/ticket/contact para terceiro.
- `Enable Audio Transcription` pode processar áudio por serviço externo/IA.
- `External ChatBot` pode entregar conversa a bot externo.

## 2. Queue Categories

**Rota:** `/queuecategories`  
**Menu:** Categories em Administration

### Finalidade

Organizar filas por categorias.

### Elementos observados

- Busca `Search categories...`.
- Botão `ADD`.
- Estado vazio: `No categories registered. Click 'Add' to create your first category.`

### Funcionamento inferido

- Categorias ajudam a agrupar filas no atendimento, filtro e administração.
- Deve ser configurado antes de criar muitas filas.

## 3. Connections

**Rota:** `/connections`  
**Menu:** Connections

### Finalidade

Gerir conexões/canais de WhatsApp/API.

### Tela observada

- Busca `Search by name, number...`.
- Conexão observada: `asda`.
- Dados visíveis:
  - Tipo/estado: `QR Code`.
  - `Number: Not informed`.
  - `IP: 157.240.0.60`.
  - `Cluster: CLUSTER_6_BR`.
  - `ID: #150`.
  - `Updated: 31/07/26 04:00`.

### Ações observadas

- `VIEW EVENTS` — ver eventos da conexão.
- `IMPORT SESSION` — importar sessão existente.
- `VIEW QR CODE` — abrir QR Code para conexão.
- `GET PAIR CODE` — gerar código de pareamento.
- `PASSKEY` — ação de autenticação/credencial de sessão.
- `DELETE SESSION` — remover sessão da conexão.
- `CLOSE ALL` — fechar todos os tickets da conexão ou sessão.
- `CLOSE PENDING` — fechar tickets pendentes.

### Funcionamento inferido

- Conexões controlam sessão WhatsApp e são usadas por tickets, filas e API.
- A conexão define o token usado nos endpoints externos.
- QR Code/Pair Code são métodos de pareamento.
- `VIEW EVENTS` provavelmente mostra eventos de webhook/conexão.

### Cuidados críticos

- **Não clicar em `DELETE SESSION`, `CLOSE ALL`, `CLOSE PENDING` sem confirmação**, pois podem derrubar sessão ou encerrar tickets.
- QR/Pair Code podem expor autenticação do canal.
- Token da conexão é segredo operacional.

## 4. Team / Users

**Rota:** `/users`  
**Menu:** Team

### Finalidade

Gerenciar usuários, papéis, status online/offline, filas associadas e operações administrativas em tickets/carteira.

### Tela observada

- Busca `Search...`.
- Botão `ADD USER`.
- Usuários listados com:
  - Avatar/inicial.
  - Nome.
  - Perfil (`Administrator` ou `User`).
  - Status (`Online` / `Offline`).
  - ID.
  - E-mail.
  - Filas associadas.

### Ações por usuário observadas

- `CLOSE TICKETS` — encerrar tickets do usuário.
- `TRANSFER TICKETS` — transferir tickets do usuário.
- `TRANSFER PORTFOLIO` — transferir carteira/leads/contatos.

### Usuários observados

- `iKali` — Administrator, Online, ID 104, filas Entrada/Atendimento IA/Victor.
- `cs15` — Administrator, Offline, ID 76.
- `Victor` — User, Offline, ID 74.
- `Victor` — Administrator, Online, ID 68, e-mail Victor, filas Victor Tech IA/Entrada/Atendimento IA/Victor.

### Funcionamento inferido

- Usuários podem ser administradores ou operadores comuns.
- Associação a filas controla visibilidade/atendimento.
- Operações de transferência/fechamento são úteis para ausência/offboarding.

### Cuidados

- `CLOSE TICKETS`, `TRANSFER TICKETS` e `TRANSFER PORTFOLIO` afetam dados reais de atendimento/carteira.
- Permissões globais de operador ficam em `Settings`, não só na tela Team.

## 5. Activity Log / Audit Logs

**Rota:** `/audit-logs`  
**Menu:** Activity Log

### Finalidade

Auditoria de ações administrativas e operacionais.

### Elementos observados

- Botão `EXPORT CSV`.
- Botão `REFRESH`.
- Métricas:
  - `TOTAL LOGS`.
  - `BLOCKED ACTIONS`.
  - `MONITORED USERS`.
- Filtros:
  - busca por IP/detalhes: `Search by IP or details...`.
  - `Action`.
  - `Start Date`.
  - `End Date`.
  - `CLEAR`.
- Estado observado: `No logs found`.

### Utilidade operacional

- Rastrear alterações sensíveis.
- Ver ações bloqueadas.
- Exportar evidência de auditoria.
- Monitorar usuários específicos.

## 6. Email Accounts

**Rota:** `/email-accounts`  
**Menu:** Email Accounts

### Finalidade

Cadastrar contas IMAP/SMTP para o módulo Emails.

### Elementos observados

- Botão `ADD ACCOUNT`.
- Estado vazio: `No email accounts registered.`

### Funcionamento inferido

- Cada conta habilita envio/recebimento no cliente `/emails`.
- Deve exigir servidor IMAP, SMTP, e-mail, senha/token e possivelmente TLS/porta.

### Cuidados

- Credenciais de e-mail são segredos.
- Teste de envio deve ser autorizado separadamente.

## 7. Posts Instagram

**Rota:** `/instagram-posts`  
**Menu:** Posts Instagram

### Finalidade

Listar posts/comentários do Instagram vinculados a uma conexão.

### Elementos observados

- Seletor `Conexão`.
- Botão `ATUALIZAR`.
- Mensagem: `Selecione uma conexão Instagram para ver os posts.`

### Funcionamento inferido

- Depende de conexão Instagram ativa.
- Pode servir para atendimento a comentários/DMs ou monitoramento social.

## 8. Live Visitors

**Rota:** `/visitors-live`  
**Menu:** Live Visitors

### Finalidade

Monitorar visitantes online do widget WebChat.

### Elementos observados

- Mapa Leaflet/OpenStreetMap.
- Zoom `+` / `−`.
- Contador `0 online live`.
- `Active sessions 0/0 with geolocation`.
- Estado vazio: `No visitors online right now. Share the WebChat widget and watch in real time who is browsing your site.`

### Funcionamento inferido

- Mostra sessões online com geolocalização quando o WebChat está instalado.
- Útil para monitorar visitantes em tempo real e possivelmente iniciar atendimento.
