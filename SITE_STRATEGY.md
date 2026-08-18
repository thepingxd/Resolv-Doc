# Estratégia do novo site Resolv Chat

Status: documentação estratégica. Não iniciar implementação ainda.

## Objetivo

Construir um novo site/landing page para `resolv.chat`, substituindo a página atual por uma presença SaaS B2B mais moderna, proprietária e menos genérica.

O site deve vender a Resolv Chat como uma plataforma de operação conversacional, não apenas como mais uma ferramenta de multiatendimento.

## Direção de marca

### Cores oficiais extraídas dos materiais de logo

- Roxo Resolv: `#5C068C`
- Ciano Resolv: `#68D2DF`

### Direção aprovada

O novo site deve ser voltado ao roxo. O azul marinho pode existir como base estrutural, mas não deve dominar a percepção da marca.

Papéis de cor:

- Roxo: marca, IA, ação, energia, destaque comercial.
- Azul marinho: profundidade, confiança, fundo, contraste e maturidade B2B.
- Ciano: sinal operacional, conectividade, status, automações, dados vivos.
- Branco/neutros: legibilidade e respiro.

### Paleta expandida sugerida

```text
Brand Purple 900: #2A063F
Brand Purple 800: #3B075B
Brand Purple 700: #5C068C
Brand Purple 600: #7B16C7
Brand Purple 500: #9D35F2
Brand Purple Glow: #B96CFF

Cyan 400: #68D2DF
Cyan 300: #8BE7F0
Cyan Glow: #A7F3FF

Navy 950: #070B18
Navy 900: #0B1020
Navy 850: #10172A
Navy 800: #141D33

Text Strong: #F8FAFC
Text Default: #E2E8F0
Text Muted: #94A3B8
Border/Subtle: rgba(255,255,255,0.10)
Surface: rgba(255,255,255,0.06)
```

## Identidade visual pretendida

Nome interno da direção: **Purple Command Center**.

A página deve parecer uma central operacional premium para empresas que vendem, atendem, automatizam e mensuram pelo WhatsApp e canais conectados.

Evitar:

- layout SaaS genérico de fundo branco + cards + ícones;
- estética óbvia de IA com bolhas/glow sem função;
- mockups fictícios sem relação real com o produto;
- depoimentos placeholder;
- claims comerciais não comprovados;
- excesso de seções repetindo a mesma frase.

Buscar:

- primeira dobra demonstrando o mecanismo do produto;
- UI real/sintética baseada nos módulos reais da Resolv;
- linguagem de operação: filas, tickets, protocolos, tags, agentes, canais, análise, pipeline;
- formas inspiradas no símbolo da logo: nuvem/cérebro/circuito, linhas conectadas, nós, rotas, fluxos;
- roxo como protagonista, ciano como sinal vivo e navy como ambiente.

## Produto real que deve alimentar o site

A documentação existente em `/home/victor/projects/Resolv/docs` e `/home/victor/projects/Resolv/Helper/docs` deve ser usada como fonte de verdade para evitar um site genérico.

### Módulos reais observados

- Dashboard novo e dashboard legado.
- Chats/Tickets.
- Emails.
- Busca avançada de atendimentos.
- Relatório de chamadas.
- Contatos.
- Contatos duplicados.
- Tarefas.
- Agendamentos.
- Kanban por tags, grupos, equipe e filas.
- CRM Opportunities.
- CRM Pipeline.
- Ranking de vendas.
- Produtos.
- Tags.
- Respostas rápidas.
- Chat interno.
- Help Center.
- Avaliações/NPS.
- Conexões.
- Posts Instagram.
- Contas de e-mail.
- Visitantes online.
- Filas & Chatbot.
- Usuários/equipe.
- Auditoria.
- Prompts OpenAI.
- GPT Analyzer.
- FlowBuilder nativo.
- Categorias de flow.
- Webhooks/triggers.
- File Manager para bots.
- Financeiro.
- Settings.
- Pixel Logs Meta.
- Gestão de links rastreáveis.
- Integrações.
- Comunicados.
- Backup de mensagens.

### Conceitos reais do produto

- Ticket: unidade principal da operação.
- Fila/Queue: setor operacional com regras, GPT, FlowBuilder, NPS e roteamento.
- Conexão: canal integrado, principalmente WhatsApp/API/QR/session.
- Contato: pessoa/lead/cliente com dados e campos adicionais.
- Tag: organização, Kanban, Pixel Meta e remarketing.
- FlowBuilder: automação visual vinculada a filas, tags, API e eventos.
- CRM/Oportunidade: pipeline comercial ligado a tickets/contatos.
- Settings: centro sensível que controla comportamento global, permissões, bot, transferências, storage, webhooks internos e 2FA.

## Como evitar aparência genérica de IA

### 1. Provar o produto na primeira dobra

A primeira dobra não deve ser um hero comum com headline à esquerda e card genérico à direita. Ela deve mostrar uma operação viva:

- tickets `ATTENDING`, `WAITING`, `CLOSED`;
- card de conversa com protocolo;
- fila “Vendas”, “Suporte” ou “Atendimento IA”;
- tag aplicada gerando evento Meta Pixel;
- IA resumindo motivo do contato;
- oportunidade movendo no pipeline;
- canais conectados entrando por WhatsApp, Instagram, Email ou HUB.

A tese visual deve ser: “tudo que acontece na conversa vira operação”.

### 2. Usar nomes, estados e objetos reais

Usar microcopy e labels reais extraídos do produto/documentação, como:

- `ATTENDING`, `WAITING`, `CLOSED`;
- `Search tickets...`;
- `Advanced Search`;
- `ACCEPT`, `FINISH`;
- `Protocol`, `Ticket ID`, `Queue`, `Agent`, `Tags`, `Rating`;
- `FlowBuilder`, `GPT Analysis`, `Pixel Logs`, `Link Management`;
- `Open Tickets Outside Business Hours?`;
- `Operator Views History?`;
- `Transfer Mode: With History`;
- `Meta Pixel`, `Remarketing`, `Automation Flows`.

Isso dá especificidade. Um site genérico fala “automação inteligente”; a Resolv deve mostrar “tag aplicada → evento Lead no Pixel Meta → flow de remarketing agendado”.

### 3. Construir mockups proprietários

Os mockups devem parecer derivados da plataforma Resolv, não de um dashboard SaaS qualquer.

Componentes a desenhar:

- painel lateral com grupos Main / Chats / Tools / Administration / Automation / System;
- inbox com colunas ATTENDING e WAITING;
- board Kanban por filas;
- editor de tag com abas General / META Pixel / Remarketing;
- painel GPT Analyzer com prompt e resumo;
- FlowBuilder com nós conectados;
- logs de Pixel Meta e webhooks;
- tela de Search com métricas Wait/Handle e tabela de tickets.

### 4. Usar a gramática da logo

O símbolo da logo mistura nuvem/cérebro/circuito. O site deve transformar isso em sistema visual:

- linhas ortogonais conectando cards;
- nós circulares nos pontos de decisão;
- rotas de mensagens entre canal, fila, IA, CRM e campanha;
- ícone como marca d'água e não como enfeite repetido;
- padrões de fundo com circuitos sutis baseados no símbolo.

### 5. Evitar o vocabulário visual padrão de IA

Não usar como base:

- robôs genéricos;
- cérebro neon genérico;
- bolhas 3D aleatórias;
- grids de cards iguais com ícones Lucide sem adaptação;
- gradiente roxo/azul aplicado sem lógica;
- frases vagas como “potencialize seu atendimento com IA”.

Se houver glow, ele deve sinalizar estado operacional: canal online, automação ativa, fila em pico, evento enviado.

### 6. Trabalhar com cenas operacionais reais

Cada seção importante deve contar uma cena, não apenas listar feature.

Exemplos:

- “Lead chega pelo WhatsApp, cai na fila Entrada, é qualificado pelo FlowBuilder, recebe tag Checkout, vira oportunidade no Pipeline e gera evento Meta Pixel.”
- “Cliente envia áudio, GPT Audio transcreve, GPT Analyzer resume motivo e sugere resposta para o operador.”
- “Gestor busca atendimentos por protocolo, agente, fila, tags e tempo médio para auditar a operação.”
- “Parceiro white label separa múltiplas empresas, filas e conexões sem limitar usuários.”

### 7. Prova sem inventar

Não usar depoimentos falsos ou placeholders. Se não houver cliente real aprovado, usar:

- casos por segmento sem nome;
- métricas marcadas como “substituir por dado real”;
- status público se disponível;
- prints ou mockups sintéticos rotulados como demonstração;
- conteúdo da documentação como prova de profundidade.

### 8. Ritmo e composição

Evitar página longa com vazios grandes. O novo site deve alternar:

- seções densas de produto;
- respiros narrativos;
- módulos em composição visual, não só cards;
- provas específicas;
- CTA contextual.

## Estratégia para mockups reais no site

A Resolv deve usar mockups proprietários baseados na plataforma real. O objetivo não é colocar print bruto do sistema atual se ele ainda não estiver visualmente pronto para marketing, nem criar dashboard genérico. O caminho ideal é construir **mockups reconstruídos**: telas desenhadas para marketing, mas com entidades, labels, estados e fluxos reais do produto.

### Tipos de mockup

#### 1. Print real higienizado

Uso: prova de produto quando a tela real já estiver visualmente forte.

Processo:

- acessar ambiente de teste/demonstração;
- configurar dados fictícios, sem PII ou dados reais de cliente;
- capturar screenshot em resolução alta;
- borrar/remover números, nomes, tokens e mensagens sensíveis;
- aplicar moldura/browser/device frame no site.

Vantagem: máxima autenticidade.

Risco: pode herdar inconsistências visuais do app atual e expor dados sensíveis se não houver checklist.

#### 2. Mockup reconstruído fiel

Uso recomendado para o novo site.

Processo:

- pegar a estrutura real documentada em `/docs` e `/Helper/docs`;
- redesenhar componentes em HTML/CSS/SVG/React/Astro com estética da landing;
- manter labels reais: `ATTENDING`, `WAITING`, `CLOSED`, `Protocol`, `Queue`, `Agent`, `Tags`, `GPT Analysis`, `Pixel Logs`, `FlowBuilder`;
- usar dados sintéticos plausíveis e rotulados internamente como demo;
- exportar como componente vivo no site ou screenshot gerado pelo próprio build.

Vantagem: parece produto real, mas com acabamento comercial.

Risco: se simplificar demais, vira genérico. Cada tela precisa ter detalhes operacionais específicos da Resolv.

#### 3. Diagrama operacional interativo

Uso: hero e seções de fluxo.

Processo:

- criar uma cena que conecta canal → ticket → fila → IA → tag → CRM → Pixel/API;
- usar linhas/nós inspirados no símbolo da logo;
- animar estados com parcimônia: online, evento enviado, tag aplicada, ticket aceito;
- não fingir tela real completa, e sim explicar o mecanismo do produto.

Vantagem: memorável e proprietário.

Risco: se virar só efeito visual, perde credibilidade. Precisa carregar labels e objetos reais.

### Mockups prioritários

#### Hero: Operation Command Scene

Composição recomendada:

- painel central de `Tickets` com colunas `ATTENDING` e `WAITING`;
- cards de contato com protocolo, fila, conexão e tag;
- painel lateral reduzido com grupos reais: Main, Chats, Tools, Administration, Automation, System;
- cartão de IA: `GPT Analyzer` resumindo motivo do contato;
- cartão de evento: `Meta Pixel • Lead sent`;
- mini pipeline com oportunidade movendo estágio;
- linhas ciano conectando os eventos.

Mensagem visual: uma conversa não fica isolada; ela aciona operação, automação e dados.

#### Seção IA: GPT Analyzer / Assist

Mostrar:

- áudio recebido;
- transcrição;
- resumo do atendimento;
- motivo detectado;
- sugestão de resposta;
- ação do operador.

Labels reais possíveis:

- `GPT Analysis`;
- `Prompt OPEN.AI`;
- `Queue: Atendimento IA`;
- `Model`;
- `Summary`;
- `Next best reply`.

#### Seção automação: FlowBuilder + Tags

Mostrar:

- nós de FlowBuilder;
- tag `Checkout` ou `Compra finalizada`;
- aba `META Pixel`;
- aba `Remarketing`;
- `Automation Flows`;
- evento `Lead`.

Essa é uma tela muito específica da Resolv e ajuda a fugir do genérico.

#### Seção gestão: Search / Auditoria

Mostrar:

- filtros por usuário, conexão, status, tag, contato, fila, protocolo e período;
- métricas `Wait` e `Handle`;
- tabela com `PROTOCOL`, `TICKET ID`, `CONTACT`, `CONNECTION`, `AGENT`, `QUEUE`, `TAGS`, `RATING`.

Mensagem visual: gestor consegue auditar e medir a operação.

#### Seção CRM: Pipeline / Kanban

Mostrar:

- Kanban por filas ou tags;
- oportunidade ligada ao contato/ticket;
- estágios comerciais;
- ranking ou metas se útil.

### Regras de segurança e privacidade para mockups

- Nunca usar dados reais de clientes em screenshot público.
- Não mostrar telefone completo, CPF/CNPJ, e-mail real, endereço, tokens, Pixel ID, OpenAI token, S3 key/secret, webhooks reais ou payload bruto.
- Se usar print real, higienizar antes de versionar no repositório.
- Preferir dados sintéticos plausíveis: empresas fictícias, nomes comuns, números mascarados.
- Não prometer métricas sem confirmação.

### Dados sintéticos recomendados

Usar cenas realistas sem parecer Lorem Ipsum:

- Empresa: `Loja Aurora`, `Clínica São Bento`, `DX Barbearia`, `Rede Norte`, `Ótica Prisma`.
- Filas: `Entrada`, `Vendas`, `Suporte`, `Financeiro`, `Atendimento IA`.
- Tags: `Checkout`, `Compra finalizada`, `Lead quente`, `Pós-venda`, `Urgente`.
- Eventos: `Lead`, `Purchase`, `Contact`, `Schedule`.
- Estados: `ATTENDING`, `WAITING`, `CLOSED`.
- Protocolos mascarados: `#RC-2048`, `#RC-2051`, `#RC-2057`.

### Formatos de entrega dos mockups

- Componentes HTML/CSS/SVG vivos dentro do site para hero e seções animadas.
- Screenshots renderizados do próprio componente para Open Graph e imagens estáticas.
- PNG/WebP apenas para prints reais higienizados ou cenas complexas.
- SVG para diagramas, circuitos e linhas derivadas da logo.

## Headline/posicionamento em aberto

Possíveis teses:

1. “A central de comando para operações que vendem e atendem pelo WhatsApp.”
2. “Controle cada conversa, fila, canal e automação em uma única plataforma.”
3. “Transforme conversas em atendimento, vendas, automação e dados operacionais.”

Escolher antes do design final.

## Próximos passos quando iniciar criação

1. Criar pasta dedicada do novo site.
2. Escolher stack: Astro + Tailwind recomendado para landing leve/SEO.
3. Copiar materiais de marca para `public/brand/`.
4. Criar `PRODUCT.md` com verdade do produto.
5. Criar `DESIGN.md` apenas depois de consolidar ou construir a direção visual.
6. Construir primeiro protótipo sem usar depoimentos/claims não comprovados.
7. Fazer revisão desktop/mobile e ajustar.
