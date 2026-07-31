# 01 — Chats, tickets, contatos, busca, tarefas e agenda

## 1. Chats / Tickets

**Rota:** `/tickets`  
**Menu:** Chats

### Finalidade

Tela principal da operação. É onde operadores visualizam tickets em atendimento e aguardando, aceitam atendimentos, finalizam tickets, filtram a fila e acessam a conversa.

### Elementos observados

- Botão `New` — provável criação/início manual de conversa/ticket.
- Busca `Search tickets...` — filtra tickets visíveis.
- `Advanced Search` — direciona para busca avançada/relatório.
- Abas/contadores:
  - `ATTENDING 4/4` — tickets em atendimento ativo.
  - `WAITING 2/2` — tickets aguardando.
- Filtros/atalhos na barra:
  - ordenar tickets.
  - mostrar todos os serviços/conexões.
  - visualização individual.
  - mostrar status open.
  - filtro por filas.
  - filtro por tags.
  - filtro por conexões.
  - filtro por usuários.
  - filtro All.

### Cards de ticket observados

Cada card pode mostrar:

- Avatar/inicial do contato.
- Nome ou número do contato.
- Idade do ticket/última atividade, ex.: `(72 d ago)`.
- Prévia da mensagem, inclusive `Áudio...`.
- Conexão/fila/operador.
- Status como `Waiting`.
- Contadores e data/hora.
- Ações rápidas em tickets aguardando:
  - `ACCEPT` — aceitar atendimento.
  - `FINISH` — finalizar sem aceitar ou encerrar ticket pendente.
- Ícone `Add to favorites` — favoritar ticket.

### Funcionamento inferido

- Tickets `WAITING` precisam ser aceitos para ir para atendimento ativo.
- Tickets `ATTENDING` já estão atribuídos/abertos para operador ou fila.
- A tela centraliza atendimento humano, ações manuais e entrada/saída dos fluxos automáticos.
- Operadores podem ter permissões diferentes para visualizar histórico, tickets fechados, grupos, notificações e todos os serviços, conforme `Settings`.

### Cuidados

- Não clicar `FINISH` em tickets reais sem intenção: pode encerrar atendimento.
- Não usar `New` para disparo externo nesta fase; criação de conversa pode enviar mensagem dependendo do fluxo.
- Qualquer teste real de mensagem deve ficar para o teste final autorizado.

## 2. Search / Busca de atendimentos

**Rota:** `/atendimentos`  
**Menu:** Search

### Finalidade

Relatório/busca avançada de tickets e avaliações, com filtros granulares e exportação.

### Abas observadas

- `Tickets`
- `Ratings`

### Métricas observadas

- `TOTAL RESULTS`
- `AVERAGE TIMES`
  - `Wait`
  - `Handle`
- `DOWNLOAD RESULTS`

### Filtros observados

- `Filter by Users`
- `Filtro por Conexão`
- `Filter by Status`
- `Origin: all`
- `Filtro por Tags`
- `Filter by Contact`
- `Queues`
- `Include transfers` checkbox.
- `Protocol` (`numberInput`).
- `Start Date` (`datetime-local`).
- `End Date` (`datetime-local`).
- `Filtro por Encerramento`.
- `Text in message` (`textInput`).
- Botão `SEARCH SERVICES`.

### Tabela observada

Colunas:

- `PROTOCOL`
- `TICKET ID`
- `CONTACT`
- `CONNECTION`
- `AGENT`
- `DATES`
- `TIMES`
- `QUEUE`
- `START`
- `TRANSFERS`
- `TAGS`
- `RATING`
- `CLOSING REASON`
- `ACTIONS`

### Utilidade operacional

- Auditoria de atendimento.
- Localizar tickets por protocolo/ticket/contact/mensagem.
- Medir tempos de espera e atendimento.
- Ver histórico de transferências e encerramento.
- Exportar resultados para análise externa.

## 3. Contacts / Contatos

**Rota:** `/contacts`  
**Menu:** Contacts

### Finalidade

Cadastro e gestão de contatos/leads/clientes.

### Tela principal observada

- Busca `Search...`.
- Botão `IMPORT / EXPORT`.
- Botão `ADD CONTACT`.
- Estatísticas:
  - `Today` — novos contatos hoje.
  - `This Week` — últimos 7 dias.
  - `This Month` — mês atual.
  - `Total` — total de contatos.
- Botão `Hide Statistics`.

### Tabela observada

Colunas:

- `NAME`
- `WHATSAPP NUMBER`
- `E-MAIL`
- `LAST INTERACTION`
- `STATUS`
- `ACTIONS`

Status observado: `Active`.

### Formulário Add Contact observado

Título: `Add contact`.

Texto de ajuda:

> Ao adicionar um contato, selecione o código do país (DDI) correto e digite o número sem espaços ou caracteres especiais.

Campos:

#### Contact data

- `Name`
- `Number`
  - placeholder: `5511987654321`
  - ajuda: número completo com código do país.

#### Contact Information

- `E-Mail`

#### Personal Data

- `Tax ID` / CPF-CNPJ.
- `Gender`.
- `Birthday` (`datetime-local`).

#### Location

- `State`.
- `City`.
- `Address`.
- `Reference / Referral`.

#### Special Settings

- `Disable chatbot for this contact` — desativa bot para contato específico.
- `Shared` — contato aparece no modal "Send Contact" para todos os agentes da empresa.

#### Additional information

- Botão `+ ADD INFORMATION` — adiciona campos customizados.

Ações:

- `Cancel`
- `Add`

### Import / Export

A tela possui input de arquivo (`file`) no DOM. O modal não abriu na captura automática; provável fluxo de importação/exportação de CSV/planilha. Validar manualmente na próxima passada se o botão abre modal invisível, download direto ou menu.

### Cuidados

- Contato pode estar ligado a tickets, histórico e carteira; merge/edição pode afetar rastreabilidade.
- Campo `Disable chatbot` é crítico para clientes que não devem cair em automação.

## 4. Duplicate Contacts

**Rota:** `/contacts-duplicates`  
**Menu:** Duplicate Contacts

### Finalidade

Detectar contatos duplicados e mesclar registros.

### Elementos observados

- Grupos por critério: `Ninth digit`.
- Cada grupo mostra quantidade de contatos.
- Botão `MERGE` por grupo.
- Opção `KEEP` com radio button para definir registro principal.
- Paginação `PREVIOUS` / `NEXT`.

### Dados exibidos por contato

- Inicial/avatar.
- Nome.
- Número.
- E-mail quando existe.
- Quantidade de tickets.
- Quantidade de mensagens.

### Funcionamento inferido

- O operador escolhe qual contato manter (`KEEP`) e usa `MERGE` para juntar duplicados.
- Critérios incluem variações com nono dígito no Brasil.

### Cuidados

- Merge é ação destrutiva/lógica: não executar sem plano, pois altera relacionamento de tickets/mensagens com contato.

## 5. Emails

**Rota:** `/emails`  
**Menu:** Emails

### Finalidade

Cliente integrado para contas de e-mail cadastradas.

### Elementos observados

- Mensagem: `No account linked. Ask the admin.`
- Botão `NEW MESSAGE`.
- Abas:
  - `INBOX`
  - `SENT`
- Estado vazio: `No messages in this folder. Select a message to read.`

### Dependência

Depende de contas cadastradas em `Email Accounts` (`/email-accounts`).

### Cuidados

- `NEW MESSAGE` pode enviar e-mail real se uma conta estiver vinculada. Não testar envio sem autorização pontual.

## 6. Calls Report

**Rota:** `/calls-report`  
**Menu:** Calls

### Finalidade

Relatório de chamadas.

### Métricas observadas

- `Total Calls`
- `Outbound`
- `Inbound`
- `Service Rate`
- `No Atendidas`
- `Average Time`
- `Total`

### Filtros observados

- Data início.
- Data fim.
- Type.
- Status.
- Operator.
- Connection.
- Recording.
- Search number.

### Ações

- `EXPORT CSV`.

### Tabela observada

Colunas:

- `DATE/TIME`
- `TYPE`
- `FROM`
- `TO`
- `CONTACT`
- `OPERATOR`
- `STATUS`
- `DURATION`
- `CONVERSATION TIME`
- `RECORDING`
- `ACTIONS`

## 7. Tasks

**Rota:** `/todolist`  
**Menu:** Tasks

### Finalidade

Gestão de tarefas internas relacionadas ou não a contatos/tickets.

### Elementos observados

- Busca `Search tasks...`.
- Botão `NEW TASK`.
- Métricas:
  - `Total Tasks`
  - `Completed`
  - `Pending`
  - `High Priority`
  - `Medium Priority`
  - `Low Priority`
- Filtros:
  - Status: `All`.
  - Priority: `All`.
  - Sort by: `Due Date`.
  - Scope: `All mine`.
  - User.

### Estado vazio

`No tasks found. Click the button above to create your first task.`

### Funcionamento inferido

- Tarefas têm status, prioridade, vencimento e escopo/usuário.
- Servem para follow-up operacional fora da conversa.

## 8. Schedules

**Rota:** `/schedules`  
**Menu:** Schedules

### Finalidade

Agenda de ações programadas.

### Elementos observados

- Busca: `Search by name, phone, message or status...`.
- Botão `NEW SCHEDULE`.
- Visões:
  - `MONTH`
  - `DAY`
  - `HISTORY`
- Botão `TODAY`.
- Calendário mensal.

### Funcionamento inferido

- Agenda controla mensagens ou lembretes programados por data/hora.
- Histórico permite ver execuções passadas.

### Cuidados

- Não criar agendamento com envio externo sem autorização final, porque pode disparar mensagem real.
