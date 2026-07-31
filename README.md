# Resolv-Doc

Documentação operacional da plataforma Resolv Chat e da Central de Ajuda/Helper.

## Conteúdo

### Plataforma (`app.resolv.chat`)

Documentação criada por inspeção autenticada no ambiente de teste da Resolv Chat.

Arquivos principais:

- `docs/00-overview-geral.md` — mapa geral da plataforma e conceitos principais.
- `docs/01-chats-tickets-contatos.md` — tickets, atendimento, busca, contatos, tarefas e agenda.
- `docs/02-filas-conexoes-usuarios.md` — filas/chatbot, conexões WhatsApp, usuários, categorias e logs.
- `docs/03-automacoes-crm-kanban.md` — Kanban, CRM, FlowBuilder, prompts, webhooks e arquivos de bot.
- `docs/04-configuracoes-sistema-integracoes.md` — Settings, integrações, financeiro, anúncios, links e backups.
- `docs/05-api-resolv.md` — resumo operacional das APIs Resolv.
- `docs/99-alteracoes-e-lacunas.md` — alterações realizadas, lacunas e próximos passos.

### Helper (`help.resolv.chat`)

Documentação extraída da Central de Ajuda pública da Resolv Chat.

Arquivos principais:

- `Helper/README.md` — índice geral do Helper.
- `Helper/docs/20-apis-overview.md` — mapa geral da aba APIs.
- `Helper/docs/21-apis-endpoints-detalhado.md` — referência endpoint por endpoint.
- `Helper/docs/apis/` — documentação de APIs por seção.
- `Helper/docs/99-lacunas.md` — limitações da extração e próximos passos.
- `Helper/raw/all_docs.json` — dump bruto dos docs via WordPress REST API.

## Escopo e segurança

- Repositório privado.
- Não contém credenciais reais intencionalmente.
- Exemplos de API com `Bearer ***`, placeholders e tokens genéricos vieram da documentação pública.
- Nenhum endpoint externo foi chamado para gerar esta documentação.
- Nenhuma mensagem real foi disparada via API durante a coleta.

## Origem

- Plataforma: `https://app.resolv.chat`
- Helper: `https://help.resolv.chat`

## Manutenção recomendada

1. Atualizar a documentação sempre que a plataforma ou a Help mudarem.
2. Antes de cada push, rodar varredura de segredos/PII.
3. Validar endpoints críticos em ambiente de teste antes de usar em produção.
