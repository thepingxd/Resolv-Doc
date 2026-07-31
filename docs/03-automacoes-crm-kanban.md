# 03 — Automação, CRM e Kanban

## 1. Tags

**Rota:** `/tags`  
**Menu:** Tags

### Finalidade

Etiquetas usadas para classificação, filtros, Kanban, automações, Pixel Meta e remarketing.

### Tela principal observada

- Busca `Search tags...`.
- Filtro `All Tags`.
- Botão `NEW TAG`.
- Ações por tag:
  - `View Contacts`.
  - `Edit`.
  - `Delete`.
- Tags observadas com nome, tipo/categoria, ID, prioridade e quantidade de tickets.

Exemplos observados:

- `Antes x Depois - Compra finalizada` — Atendimento / Pixel META — ID #95 — Priority 0 — Tickets 1.
- `Antes x Depois - Checkout` — ID #94.
- `Antes x Depois - Contato` — ID #93.

### Formulário New Tag observado

Título: `New Tag`  
Descrição: `Configure tags for organization and automation`.

Abas:

- `General`
- `META Pixel`
- `Remarketing`

#### Aba General

Campos:

- `Name` — nome da tag.
- `Color` — cor hexadecimal; padrão observado `#2196f3`.
- `Tag Type` — botão/select; valor padrão observado `Attendance`.
- `Kanban` — botão/select; padrão `Disabled`.
- `Sorting` — prioridade numérica; ajuda: `Set the priority (0 = highest)`.

Texto de ajuda:

> Tags with lower priority (0) appear first. Use Kanban for board visualization.

#### Aba META Pixel

Campos:

- `Access Token` — token de acesso Meta Pixel.
- `Pixel ID` — ID do Pixel.
- `Event Name` — nome do evento enviado.
- `Custom Data` — dados customizados.
- `Source` — origem.

Texto de ajuda:

> Configure the Facebook Pixel for conversion tracking and custom events.

#### Aba Remarketing

Campos/opções:

- `Automation Flows` — fluxo(s) associados.
- `When?` — quando disparar; padrão `DESABILITADO`.
- `Pause Automatically` — horário de pausa automática.
- `Restart Automatically` — horário de retomada.
- `Send on Weekends and National Holidays` — padrão `Disabled`.

Texto de ajuda:

> Configure automatic remarketing flows with custom schedules and weekend control.

### Ações

- `Cancel`
- `Add`

### Funcionamento inferido

- Tags podem ser simples etiquetas ou gatilhos para visualização/automação.
- Ativar Kanban faz a tag virar coluna/agrupador no board.
- Configuração Meta Pixel envia eventos de conversão quando a tag é aplicada.
- Remarketing dispara flows conforme regra/horário.

### Cuidados

- Pixel Access Token é segredo.
- Remarketing pode disparar mensagens/flows para contatos reais; validar em teste isolado.

## 2. Quick Replies

**Rota:** `/quick-messages`  
**Menu:** Quick Replies

### Finalidade

Cadastrar respostas rápidas para operadores usarem no atendimento.

### Tela observada

- Busca `Search`.
- Filtros:
  - `Filter by Queue`.
  - `Filter by User`.
- Botão `VIEW ALL`.
- Botão `ADD`.
- Estado: `No quick reply registered`.

### Funcionamento inferido

- Respostas podem ser globais, por fila ou por usuário.
- Ajudam a padronizar mensagens frequentes e reduzir tempo de atendimento.

### Cuidados

- Se a resposta rápida incluir links, termos legais ou instruções, deve passar revisão de conteúdo.

## 3. Kanban

### 3.1 Kanban por tags

**Rota:** `/kanban`

Elementos observados:

- Busca `Search by contact, message or ticket...`.
- Filtro `Status` com opção `Open`.
- Métricas:
  - `Total`
  - `Open`
  - `Pending`
  - `Closed`
- Estado: `No tags registered. Create tags in the settings menu to organize your tickets`.

Finalidade:

- Visualizar tickets em board por tags habilitadas para Kanban.

### 3.2 Kanban Groups

**Rota:** `/kanbangrupos`

Elementos:

- Status `All`.
- Métricas total/open/pending/closed.
- Estado: `No groups registered. Create tags/groups in the settings menu to organize your tickets`.

Finalidade:

- Board por grupos de tags/categorias.

### 3.3 Kanban Overview / Team

**Rota:** `/kanbanteam`

Elementos:

- Status `Open`.
- Métricas total/open/pending/closed.
- Estado semelhante a tags.

Finalidade:

- Visão de equipe sobre tickets no Kanban.

### 3.4 Kanban Queues

**Rota:** `/kanbanfilas`

Elementos observados:

- Busca por contato/mensagem/ticket.
- Status `All`.
- Métricas total/open/pending/closed.
- Colunas por fila:
  - `Pending / Waiting`.
  - `No Queue`.
  - `Atendimento IA`.
  - `Entrada`.
  - `Victor`.
- Cards mostram contato, ticket/protocolo, operador/status.

Finalidade:

- Enxergar distribuição de tickets por fila em formato board.

## 4. CRM — Opportunities

**Rota:** `/oportunidades`

### Finalidade

Lista de oportunidades comerciais.

### Elementos observados

- Busca `Search...`.
- Estado vazio: `No opportunities found`.

### Funcionamento inferido

- Oportunidade representa negócio/venda associada a contato, produto e estágio.

## 5. CRM — Pipeline

**Rota:** `/pipeline`

### Finalidade

Pipeline comercial com estágios, valores, conversão e criação de oportunidades.

### Elementos observados

Métricas:

- `Active Opportunities`.
- `Sales Won`.
- `Sales Lost`.
- `Value Won`.
- `Value Lost`.
- `Conversion Rate`.
- `Average Ticket`.

Filtros/controles:

- Busca `Search opportunities...`.
- `View` com opção `My Lanes`.
- `Stages`.
- `Period` com opção `All`.
- `Value` com opção `All`.
- `CRM Tags`.
- Botão `CREATE FIRST OPPORTUNITY`.

Estado vazio:

`No opportunities found. Create your first opportunity to get started!`

### Funcionamento inferido

- Pipeline organiza oportunidades em estágios/lane.
- Permite medir ganho/perda, valor e taxa de conversão.
- Pode ser usado junto com tickets e contatos.

## 6. Sales Ranking

**Rota:** `/sales-ranking`

### Finalidade

Ranking gamificado de vendas por equipe/operador.

### Elementos observados

- `Team goal`.
- Botão `SET GOALS`.
- Botão `REFRESH`.
- Filtro por mês (`month`).
- Cards:
  - `TOTAL SALES`.
  - `GOAL REACHED`.
  - `TOP SELLER`.
  - `AVERAGE TICKET`.
- Podium: `TOP 3 OF THE MONTH`.
- Filtros de ranking:
  - `ALL`.
  - `GOAL 100%`.
  - `AT RISK`.

Estado observado:

`No sales in the period. Set the goals and register won opportunities in the pipeline.`

### Funcionamento inferido

- Ranking depende de oportunidades marcadas como ganhas no Pipeline.
- Metas são configuráveis por período/equipe/usuário.

## 7. Products

**Rota:** `/products`

### Finalidade

Catálogo de produtos usado pelo CRM/oportunidades.

### Elementos observados

- Busca `Search products...`.
- Botão `ADD PRODUCT`.
- Estado vazio: `No products found`.

### Funcionamento inferido

- Produtos alimentam oportunidades e cálculo de ticket médio/vendas.

## 8. Prompts OPEN.AI

**Rota:** `/prompts`

### Finalidade

Cadastro de prompts GPT usados por setores/filas.

### Tela observada

- Botão `ADD PROMPT`.
- Prompts existentes:
  - `Atendente` — sector `Entrada` — max tokens `1000`.
  - `Prompt Otimizado` — sector `Victor` — max tokens `100`.

### Campos listados na tabela

- Nome do prompt.
- Sector/fila.
- Max tokens.

### Funcionamento inferido

- Fila pode selecionar um prompt GPT para atendimento automatizado.
- Max tokens limita resposta/custo/tempo.

## 9. GPT Analysis

**Rota:** `/gpt-analyzer`

### Finalidade

Configurar recurso de análise de conversas por IA.

### Texto explicativo observado

> GPT Analyzer is the feature that analyzes customer service conversations using Artificial Intelligence. Here you can configure the prompt (instruction sent to the model) and the OpenAI model used to generate the analyses. The API key (OpenAI token) is configured in the system general settings.

### Campos observados

- `OpenAI Model`.
- `Model` — select com fallback.
- `Custom Model` — modelo manual.
- `Analysis Prompt` — textarea `Enter the analysis prompt...`.

### Estado observado

- `Using default model list. Configure the OpenAI key in settings to load models from your account.`
- `Fallback list — check the OpenAI token.`
- `Selected model: gpt-5.4-mini`.

### Ações

- `DISCARD CHANGES`.
- `RESET TO DEFAULT`.
- `SAVE SETTINGS`.

### Funcionamento inferido

- O prompt é enviado como system message.
- Conteúdo da conversa é anexado automaticamente depois do prompt.
- Token OpenAI é configurado em `Integrations`/`Settings`.

## 10. Native FlowBuilder

**Rota:** `/flowbuilders`

### Finalidade

Criar/importar fluxos nativos de automação.

### Tela observada

- Filtro `Category` com `All categories`.
- Input file para importação.
- Busca `Search flows...`.
- Botões:
  - `IMPORT`.
  - `ADD FLOW`.
- Fluxos existentes:
  - `[ENTRADA]` — Active.
  - `API PRO` — Active.
  - `Resolv.Chat API PRO 2` — Active.
  - `Resolv.Chat DX Barbearia` — Active.
  - `Entrada` — Active.

### Funcionamento inferido

- FlowBuilder pode ser iniciado por fila, tag, API (`flowbuilderStart`) ou evento.
- Import permite trazer JSON/arquivo de fluxo.

## 11. Flow Categories

**Rota:** `/flowcategories`

### Finalidade

Organizar FlowBuilders por categoria.

### Elementos observados

- Busca `Search categories...`.
- Botão `ADD`.
- Categoria observada:
  - `Resolv.Chat` — `2 flows`.

## 12. Webhooks | Triggers

**Rota:** `/webhooks`

### Finalidade

Criar gatilhos/webhooks para eventos da plataforma.

### Tela observada

- Busca `Search...`.
- Botão `NEW WEBHOOK | TRIGGER`.
- Webhook existente:
  - `Site Juris.Radar`.
  - Status `Active`.
  - `Total Requests 1`.

### Funcionamento inferido

- Webhooks disparam requisições HTTP para sistemas externos em eventos específicos.
- Triggers podem ser usados para automação/eventos internos.

### Cuidados

- Webhook pode enviar dados sensíveis de ticket/contato/mensagem.
- Validar assinatura/autenticação, retry, idempotência e payload mínimo.

## 13. File Manager

**Rota:** `/bot-files`

### Finalidade

Gerenciar arquivos usados por bots/flows.

### Elementos observados

- Busca `Search`.
- Botão `ADD`.
- Estado vazio: `No bot files registered. Click 'Add' to create the first one`.

### Funcionamento inferido

- Armazena arquivos para envio por bot/FlowBuilder ou respostas automáticas.
