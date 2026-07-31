# 00 — Overview geral da Resolv Chat

## 1. O que a plataforma é

A Resolv Chat é uma plataforma omnichannel de atendimento com foco em WhatsApp, tickets, filas, automações, CRM, relatórios e integrações. A UI observada organiza o produto em blocos:

1. **Main** — dashboards.
2. **Chats** — operação diária de atendimento, tickets, contatos, tarefas, agenda, Kanban e CRM.
3. **Tools** — tags, respostas rápidas, chat interno e central de ajuda.
4. **Administration** — avaliações, conexões, e-mail, visitantes, filas, usuários e auditoria.
5. **Automation** — prompts de IA, análise GPT, FlowBuilder, categorias de fluxo, webhooks e arquivos de bot.
6. **System** — financeiro, configurações gerais, logs de Pixel Meta, links rastreáveis, integrações, anúncios e backup de mensagens.

## 2. Navegação principal observada

### Main

| Menu | Rota observada | Finalidade |
|---|---|---|
| Dashboard | `/` | Dashboard novo com KPIs de atendimento, filtros por conexão e cards de análise. |
| Dashboard (legacy) | `/dashboard_legado` | Dashboard antigo com métricas resumidas, filtros de data e visão agrupada. |

### Chats

| Menu | Rota observada | Finalidade |
|---|---|---|
| Chats | `/tickets` | Caixa operacional de tickets: atender, aceitar, finalizar, buscar, filtrar por fila/tag/conexão/usuário. |
| Emails | `/emails` | Cliente de e-mail integrado por contas IMAP/SMTP. |
| Search | `/atendimentos` | Busca avançada/relatório de atendimentos/tickets e avaliações. |
| Calls | `/calls-report` | Relatório de chamadas/telefonia. |
| Contacts | `/contacts` | Cadastro, importação/exportação e busca de contatos. |
| Duplicate Contacts | `/contacts-duplicates` | Detecção e merge de contatos duplicados. |
| Tasks | `/todolist` | Lista de tarefas com prioridade, status, escopo e usuário. |
| Schedules | `/schedules` | Agenda/calendário de envios ou lembretes. |
| Kanban | `/kanban` | Board por tags/status de tickets. |
| Kanban Groups | `/kanbangrupos` | Board por grupos/tags agrupadas. |
| Kanban Overview | `/kanbanteam` | Visão geral de Kanban por equipe. |
| Kanban Queues | `/kanbanfilas` | Board de tickets por filas. |
| CRM Opportunities | `/oportunidades` | Lista de oportunidades comerciais. |
| CRM Pipeline | `/pipeline` | Pipeline comercial por estágios, valores e conversão. |
| Sales Ranking | `/sales-ranking` | Ranking gamificado de vendas por metas. |
| Products | `/products` | Catálogo de produtos para oportunidades/CRM. |

### Tools

| Menu | Rota observada | Finalidade |
|---|---|---|
| Tags | `/tags` | Etiquetas de organização, Kanban, Pixel Meta e remarketing. |
| Quick Replies | `/quick-messages` | Respostas rápidas reutilizáveis por fila/usuário. |
| Internal Chat | `/chats` | Chat interno entre operadores. |
| Help Center | `/helps` | Central de ajuda/base de conhecimento. |

### Administration

| Menu | Rota observada | Finalidade |
|---|---|---|
| Ratings | `/ratings` | Modelos de avaliação/NPS. |
| Ratings Report | `/ratings/report` | Relatório de avaliações. |
| Connections | `/connections` | Gestão de conexões WhatsApp/API/QR/session. |
| Posts Instagram | `/instagram-posts` | Visualização/gestão de posts e comentários do Instagram por conexão. |
| Email Accounts | `/email-accounts` | Contas IMAP/SMTP usadas no módulo Emails. |
| Live Visitors | `/visitors-live` | Visitantes online do WebChat em mapa/tempo real. |
| Queues & Chatbot | `/queues` | Filas de atendimento, roteamento, chatbot, FlowBuilder, prompt GPT e integrações. |
| Queue Categories | `/queuecategories` | Categorias de filas. |
| Team | `/users` | Usuários, perfis, permissões, filas associadas e transferência/fechamento de tickets. |
| Activity Log | `/audit-logs` | Auditoria de ações, filtros e exportação CSV. |

### Automation

| Menu | Rota observada | Finalidade |
|---|---|---|
| Prompts OPEN.AI | `/prompts` | Prompts GPT vinculados a setores/filas. |
| GPT Analysis | `/gpt-analyzer` | Configuração do analisador GPT de conversas. |
| Native FlowBuilder | `/flowbuilders` | Criação/importação de fluxos automáticos. |
| Flow Categories | `/flowcategories` | Categorias de fluxos. |
| Webhooks \| Triggers | `/webhooks` | Webhooks/triggers externos por evento. |
| File Manager | `/bot-files` | Arquivos usados por bots/fluxos. |

### System

| Menu | Rota observada | Finalidade |
|---|---|---|
| Finance | `/financeiro` | Plano, recursos contratados e faturas. |
| Settings | `/settings` | Configurações globais de atendimento, permissões, bot, áudio, transferências, logs, storage e 2FA. |
| Pixel Logs (META) | `/pixel-logs` | Logs de retorno/eventos enviados ao Meta Pixel. |
| Link Management | `/short-links` | Links rastreáveis para WhatsApp com Pixel Meta. |
| Integrations | `/thirdpart` | Tokens/modelos de OpenAI e token omnichannel. |
| Announcements | `/announcements` | Comunicados globais aos usuários. |
| Announcement History | `/announcement-history` | Histórico de comunicados recebidos. |
| Messages Backup | `/messages-backup` | Geração de ZIP com CSV por ticket contendo mensagens. |

## 3. Conceitos centrais

### Ticket

Unidade principal de atendimento. Um ticket representa uma conversa/serviço aberto, aguardando ou encerrado. A UI usa status como:

- `open` / **ATTENDING** — ticket em atendimento ativo.
- `pending` / **WAITING** — ticket aguardando atendimento.
- `closed` / **CLOSED** — ticket finalizado.

O ticket possui pelo menos:

- ID interno do ticket.
- Protocolo público/operacional.
- Contato.
- Fila.
- Conexão.
- Operador/agente.
- Tags.
- Mensagens.
- Histórico/tempos.

### Fila / Queue

Fila define setor operacional e regras de atendimento. Pode ter saudação, prompt GPT, FlowBuilder, roteamento, webhooks, transcrição de áudio, NPS, fechamento obrigatório e integração com operadores.

### Conexão

Conexão representa canal integrado, principalmente WhatsApp. A conexão controla sessão, QR Code, Pair Code, passkey, API/token e eventos. O ambiente observado possui conexão `asda` com IP/cluster e ações de sessão.

### Contato

Cadastro de pessoa/lead/cliente, contendo número, e-mail, CPF/CNPJ, endereço, nascimento, campos adicionais, flags como desativar bot e compartilhado.

### Tag

Etiqueta usada para organização e automação. Pode ser só operacional, aparecer no Kanban, enviar eventos Meta Pixel e acionar remarketing/flows em horários configurados.

### FlowBuilder

Construtor nativo de fluxos. Usado por filas, tags ou API para automatizar interações, transferências, respostas e roteamento.

### CRM / Oportunidade

Camada comercial sobre tickets/contatos. Possui oportunidades, pipeline, produtos, estágio, valor ganho/perdido, ranking e metas.

### Configurações globais

Settings é a tela mais sensível. Controla permissões de operadores, comportamento de bot, áudio, transferências, logs, webhooks internos, storage remoto e 2FA. Qualquer alteração aqui pode mudar a operação inteira.

## 4. Estado do ambiente observado

- Conta logada: `iKali`.
- Saudação: `Hello iKali, Welcome to the platform Victor!`.
- Dashboard novo observou:
  - ATTENDING: 4 tickets.
  - WAITING: 3 tickets.
  - CLOSED: 35 tickets.
- Dashboard legacy observou:
  - Online: 2/4.
  - Contacts: 6618.
  - Received: 0/255.
  - Sent: 0/387.
- Plano financeiro observado:
  - Plano atual: `admin`.
  - Usuários: 15.
  - Conexões: 10.
  - Filas: 99.
  - Campanhas: Sim.

## 5. Ordem recomendada de configuração para implantação

1. **Settings** — definir comportamento global antes de operar.
2. **Team** — cadastrar usuários, papéis e filas associadas.
3. **Connections** — configurar WhatsApp/API e validar sessão/token.
4. **Queue Categories** — organizar filas por categoria se necessário.
5. **Queues & Chatbot** — criar filas, roteamento, mensagens, prompts e flows.
6. **Tags** — criar etiquetas operacionais, Kanban, Pixel e remarketing.
7. **Quick Replies** — padronizar respostas por fila/operador.
8. **FlowBuilder** — construir automações e vincular em filas/tags/API.
9. **Contacts** — importar/limpar contatos e resolver duplicados.
10. **Chats** — validar atendimento manual completo.
11. **Search / Reports / Ratings** — validar rastreabilidade e qualidade.
12. **API/Webhooks** — só no teste final, com endpoints controlados.

## 6. Áreas de maior risco operacional

- **Connections:** botões `DELETE SESSION`, `CLOSE ALL`, `CLOSE PENDING` podem derrubar ou alterar sessões/tickets.
- **Settings:** permissões globais e textos sistêmicos afetam toda a empresa.
- **Queues:** mudanças em fila podem impactar roteamento e automação de todos os tickets.
- **Webhooks/Triggers:** endpoints externos podem vazar dados ou acionar automações fora do esperado.
- **Integrations:** tokens OpenAI/Omnichannel são segredos; não devem ser expostos em docs/logs.
- **Meta Pixel:** Access Token/Pixel ID em tags/links são sensíveis.
