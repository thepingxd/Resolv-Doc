# Resolv Chat — Produto e fonte de verdade para o novo site

Status: documento de produto para orientar copy, estrutura narrativa e mockups do novo site. Não é implementação.

## 1. Fonte de verdade

Este documento consolida informações do repositório `Resolv-Doc` em `/home/victor/projects/Resolv`, incluindo:

- `docs/00-overview-geral.md`
- `docs/01-chats-tickets-contatos.md`
- `docs/02-filas-conexoes-usuarios.md`
- `docs/03-automacoes-crm-kanban.md`
- `docs/04-configuracoes-sistema-integracoes.md`
- `docs/05-api-resolv.md`
- `Helper/docs/*`
- `SITE_STRATEGY.md`

Regra: toda copy e todo mockup do site deve ser derivado desses documentos, evitando promessas vagas ou features inventadas.

## 2. Definição curta do produto

A Resolv Chat é uma plataforma omnichannel de operação conversacional para empresas que atendem, vendem, automatizam e acompanham conversas principalmente pelo WhatsApp, com suporte a tickets, filas, conexões, automações, CRM, IA, tags, webhooks, relatórios e integrações.

## 3. Posicionamento recomendado

A Resolv deve ser posicionada como uma **central de comando para operação conversacional**, não apenas como uma ferramenta de multiatendimento.

### Tese principal

Cada conversa pode virar operação: atendimento, fila, histórico, automação, tag, oportunidade, evento, relatório e integração.

### Frase de posicionamento

> A Resolv centraliza conversas, filas, automações, IA, CRM e dados operacionais para empresas que vendem e atendem por canais conectados.

### Diferenciação narrativa

A diferença não é dizer “tem IA” ou “tem atendimento via WhatsApp”. A diferença é mostrar o mecanismo completo:

```txt
canal → ticket → fila → operador/IA → tag → automação → CRM → Pixel/API → auditoria
```

## 4. Objetos reais do produto

Usar estes nomes como vocabulário de produto no site e nos mockups:

- Ticket
- Protocol
- Queue / Fila
- Connection / Conexão
- Contact / Contato
- Agent / Operador
- Tags
- ATTENDING
- WAITING
- CLOSED
- ACCEPT
- FINISH
- Search tickets...
- Advanced Search
- Ticket ID
- Queue
- Agent
- Rating
- FlowBuilder
- GPT Analysis
- Prompt OPEN.AI
- Automation Flows
- Meta Pixel
- Pixel Logs
- Remarketing
- Link Management
- Webhooks / Triggers
- CRM Opportunities
- CRM Pipeline
- Sales Ranking
- Products
- Activity Log
- Settings

## 5. Módulos que devem alimentar a landing

### 5.1 Atendimento e tickets

Fonte: `docs/01-chats-tickets-contatos.md`, `Helper/docs/06-chats-tickets.md`.

O produto organiza a operação em tickets com status, protocolo, contato, fila, operador, tags, mensagens e histórico.

Pontos de copy:

- centralize conversas em tickets operacionais;
- aceite, acompanhe e finalize atendimentos com rastreabilidade;
- visualize tickets em atendimento, aguardando e encerrados;
- busque atendimentos por contato, mensagem, protocolo, fila, tag e período.

### 5.2 Filas, equipe e conexões

Fonte: `docs/02-filas-conexoes-usuarios.md`, `Helper/docs/07-conexoes.md`, `Helper/docs/12-filas-e-chatbot.md`.

Filas são o centro da operação: conectam operadores, prompts GPT, FlowBuilder, webhooks, roteamento e automações.

Pontos de copy:

- organize setores por fila;
- conecte WhatsApp, API, QR/session e canais integrados;
- distribua atendimento por operador/fila;
- associe prompts, fluxos e webhooks a filas específicas.

### 5.3 Automação e FlowBuilder

Fonte: `docs/03-automacoes-crm-kanban.md`, `Helper/docs/13-flowbuilder.md`.

FlowBuilder permite criar automações com blocos, gatilhos e integrações. Ele pode ser iniciado por fila, tag, API, campanha, conexão, resposta rápida ou webhook trigger.

Blocos e conceitos documentados incluem:

- condição;
- conteúdo;
- departamentos;
- operador;
- pergunta;
- menu;
- variável;
- HTTP Request / Code;
- mensagem interna;
- adicionar/remover tags;
- Pixel Meta;
- horário de expediente;
- randomizador;
- rodízio;
- trocar de fluxo;
- Typebot;
- encerramento de fluxo.

Pontos de copy:

- construa fluxos com gatilhos reais de atendimento;
- mova conversas entre filas, operadores e etapas;
- acione integrações e webhooks durante a jornada;
- transforme interações em ações rastreáveis.

### 5.4 IA / GPT Analysis / GPT Assistant

Fonte: `docs/03-automacoes-crm-kanban.md`, `Helper/docs/16-inteligencia-artificial.md`.

A plataforma possui Prompts OPEN.AI, GPT Analysis e recursos de GPT Assistant. A documentação cita comandos capazes de transferir fila, atribuir tag, remover tag e encerrar ticket.

Pontos de copy:

- use IA no contexto do atendimento, não como camada decorativa;
- resuma conversas, detecte motivos e apoie operadores;
- associe prompts a setores/filas;
- use comandos estruturados para ações operacionais quando configurado.

Evitar prometer autonomia total ou “IA resolve tudo”. Falar como assistente operacional e análise contextual.

### 5.5 Tags, Kanban, Meta Pixel e remarketing

Fonte: `docs/03-automacoes-crm-kanban.md`, `Helper/docs/25-tags.md`.

Tags organizam atendimentos, habilitam Kanban, acionam Meta Pixel e podem iniciar fluxos de remarketing.

Pontos de copy:

- classifique atendimentos por intenção, etapa ou resultado;
- transforme tags em colunas Kanban;
- envie eventos Meta Pixel quando uma tag é aplicada;
- conecte remarketing e automação ao histórico do contato.

### 5.6 CRM, pipeline e vendas

Fonte: `docs/03-automacoes-crm-kanban.md`, `Helper/docs/apis/crm.md`.

A plataforma possui oportunidades, pipeline, produtos, ranking de vendas e tags CRM.

Pontos de copy:

- acompanhe oportunidades ligadas a tickets e contatos;
- organize etapas comerciais em pipeline;
- conecte atendimento e vendas em uma mesma operação;
- veja ranking, produtos e ticket médio quando configurado.

### 5.7 Busca, auditoria e gestão

Fonte: `docs/01-chats-tickets-contatos.md`, `docs/02-filas-conexoes-usuarios.md`, `docs/04-configuracoes-sistema-integracoes.md`.

A plataforma inclui busca avançada, relatório de chamadas, avaliações/NPS, Activity Log, settings e relatórios.

Pontos de copy:

- audite atendimentos por protocolo, fila, tag, operador e período;
- acompanhe tempos e avaliações;
- monitore ações da equipe;
- centralize configurações críticas da operação.

### 5.8 APIs, webhooks e integrações

Fonte: `docs/05-api-resolv.md`, `Helper/docs/02-apis.md`, `Helper/docs/21-apis-endpoints-detalhado.md`, `Helper/docs/28-webhooks.md`.

O produto tem APIs para mensagens, tickets, contatos, tags, filas, equipe, CRM, tarefas, mídia, webhooks e gatilhos.

Pontos de copy:

- conecte a Resolv aos sistemas internos;
- inicie fluxos por API;
- envie mensagens e interaja com tickets conforme regras da conexão;
- receba eventos por webhooks e triggers;
- integre CRM, automações e atendimento com sistemas externos.

Cuidados:

- não expor endpoints com tokens reais;
- não prometer qualquer envio fora da janela Meta sem templates aprovados;
- distinguir API, webhook e automação interna.

## 6. Público-alvo provável

Priorizar empresas que dependem de conversas para vender, atender e operar:

- operações comerciais com WhatsApp como canal central;
- suporte e atendimento multissetorial;
- times com múltiplas filas e operadores;
- negócios que precisam de automação sem perder rastreabilidade;
- gestores que precisam auditar atendimento, conversão e SLA operacional;
- parceiros/operadores com múltiplas conexões, filas e clientes.

## 7. Narrativas de uso para o site

### Cena 1 — Lead vira operação

Um lead chega pelo WhatsApp, abre ticket, cai na fila Entrada, recebe tag `Lead quente`, é qualificado por FlowBuilder, vira oportunidade no Pipeline e envia evento ao Meta Pixel.

### Cena 2 — Atendimento com IA assistida

Cliente envia mensagem ou áudio. O GPT Analysis resume o motivo, sugere resposta e ajuda o operador a decidir próxima ação. O ticket permanece rastreável por protocolo, fila, operador e tags.

### Cena 3 — Gestão e auditoria

O gestor busca tickets por protocolo, período, fila, tag, conexão e agente; analisa tempo de espera, atendimento, avaliação e histórico operacional.

### Cena 4 — Automação integrada

Uma tag aplicada em atendimento inicia remarketing, aciona FlowBuilder e envia webhook para sistema externo. A conversa deixa de ser evento isolado e entra no fluxo operacional.

### Cena 5 — CRM conectado ao atendimento

Uma conversa qualificada vira oportunidade, passa por etapas de pipeline, recebe produto/valor e entra no ranking de vendas.

## 8. Claims permitidos

Usar claims que são sustentados pela documentação:

- centraliza conversas em tickets;
- organiza atendimento por filas, operadores, conexões e tags;
- suporta automações com FlowBuilder;
- integra IA por prompts/GPT Analysis/GPT Assistant;
- possui CRM, pipeline, oportunidades, produtos e ranking;
- suporta webhooks, triggers e APIs;
- oferece busca, auditoria, avaliações e relatórios;
- permite Meta Pixel e remarketing via tags/links quando configurado;
- possui módulos de configurações, conexões, equipe, respostas rápidas, tarefas e agenda.

## 9. Claims proibidos ou pendentes

Evitar até existir prova aprovada:

- “aumente vendas em X%”;
- “reduza tempo de atendimento em X%”;
- “IA totalmente autônoma”;
- “sem limites”;
- “garantido”;
- depoimentos de clientes sem autorização;
- nomes/logos de clientes sem autorização;
- SLA, uptime ou compliance não documentados;
- preço, plano ou comparação com concorrente sem validação.

## 10. Privacidade e segurança nos mockups

Não mostrar:

- telefone completo;
- CPF/CNPJ;
- e-mail real;
- endereço real;
- nome real de cliente;
- token de conexão;
- OpenAI token;
- Pixel Access Token;
- Pixel ID real;
- webhook real;
- payload bruto com PII;
- backup de mensagens real;
- QR code/session/passkey real.

Usar dados sintéticos plausíveis:

- empresas: Loja Aurora, Clínica São Bento, DX Barbearia, Rede Norte, Ótica Prisma;
- filas: Entrada, Vendas, Suporte, Financeiro, Atendimento IA;
- tags: Checkout, Compra finalizada, Lead quente, Pós-venda, Urgente;
- protocolos: #RC-2048, #RC-2051, #RC-2057;
- status: ATTENDING, WAITING, CLOSED;
- eventos: Lead, Purchase, Contact, Schedule.

## 11. Prioridade de conteúdo para primeira landing

1. Hero mostrando o mecanismo: conversa → ticket → fila → IA/automação → CRM/dados.
2. Atendimento e tickets como base operacional.
3. FlowBuilder e tags como diferenciação.
4. IA contextual, sem exagero.
5. CRM/pipeline ligado às conversas.
6. API/webhooks para integração.
7. Gestão/auditoria para confiança B2B.
8. CTA para demonstração/conversa comercial.

## 12. Tom de voz

Direto, operacional e confiante.

Evitar:

- “potencialize” como muleta;
- buzzwords genéricas de IA;
- frases abstratas sem objeto real;
- excesso de superlativos.

Preferir:

- conversa;
- ticket;
- fila;
- operador;
- automação;
- protocolo;
- pipeline;
- tag;
- evento;
- integração;
- auditoria.

## 13. Síntese para orientar design

A Resolv deve parecer uma central de comando roxa/ciano para operação real de atendimento e vendas. O site precisa mostrar fluxos, nós, rotas e telas reconstruídas com labels reais do produto — não cards genéricos de “features”.
