# 99 — Alterações realizadas, lacunas e próxima passada

## 1. Alterações feitas na plataforma

Nenhuma alteração persistente foi feita na plataforma nesta primeira passada.

Ações executadas:

- Login no ambiente de teste.
- Navegação por telas.
- Abertura de alguns modais de criação sem salvar.
- Não foi disparada mensagem via API.
- Não foi criado dado `IKALI_TEST_*` ainda.
- Não foram alteradas configurações.

## 2. Arquivos gerados localmente

Diretório:

```txt
/home/victor/projects/Resolv/
```

Arquivos:

```txt
README.md
raw/
docs/00-overview-geral.md
docs/01-chats-tickets-contatos.md
docs/02-filas-conexoes-usuarios.md
docs/03-automacoes-crm-kanban.md
docs/04-configuracoes-sistema-integracoes.md
docs/05-api-resolv.md
docs/99-alteracoes-e-lacunas.md
```

## 3. Lacunas conhecidas

Estas áreas precisam de uma segunda passada para ficar literalmente campo-a-campo com validação de formulário, porque algumas ações exigem abrir modais específicos, abas internas ou menus que não foram totalmente renderizados na captura automática:

### Formulários ainda a detalhar profundamente

- `Quick Replies > ADD` — campos internos do formulário.
- `Ratings > ADD` — criação de modelo NPS/avaliação.
- `Email Accounts > ADD ACCOUNT` — campos IMAP/SMTP.
- `Team > ADD USER` — permissões por usuário, filas, perfil e senha.
- `Prompts OPEN.AI > ADD PROMPT` — campos completos do prompt.
- `FlowBuilder > ADD FLOW` — editor visual, tipos de nós, ações, condições.
- `Webhooks | Triggers > NEW WEBHOOK | TRIGGER` — eventos disponíveis, método, headers, payload, retries.
- `File Manager > ADD` — upload/metadata de arquivos.
- `Products > ADD PRODUCT` — campos de produto/preço/status.
- `Pipeline > CREATE FIRST OPPORTUNITY` — campos de oportunidade, estágio, produto, valor.
- `Schedules > NEW SCHEDULE` — destinatário, mensagem, data, recorrência, status.
- `Tasks > NEW TASK` — título, descrição, prioridade, vencimento, responsável.
- `Connections > VIEW EVENTS` — estrutura dos eventos de conexão.
- `Connections > IMPORT SESSION / VIEW QR CODE / GET PAIR CODE / PASSKEY` — documentar telas sem executar ações destrutivas.

### Áreas que exigem cuidado especial

- `Connections` — evitar `DELETE SESSION`, `CLOSE ALL`, `CLOSE PENDING`.
- `Finance` — evitar `MUDAR DE PLANO`, `PAGAR AGORA`.
- `Messages Backup` — evitar `GENERATE BACKUP` se não quiser exportar mensagens/PII.
- `Schedules` e envio por API — pode disparar mensagem real.
- `Birthday Message` em Settings — pode disparar automação diária.

## 4. Próxima passada recomendada

Executar inspeção de formulários controlada, criando dados `IKALI_TEST_*` quando necessário:

1. Criar `IKALI_TEST_TAG_DOC` em Tags, sem Pixel/remarketing ativo.
2. Criar `IKALI_TEST_QUEUE_DOC` em Queues, sem webhook externo e sem automação de envio.
3. Criar `IKALI_TEST_CATEGORY_DOC` em Queue Categories.
4. Criar `IKALI_TEST_QUICK_REPLY_DOC` em Quick Replies.
5. Criar `IKALI_TEST_PRODUCT_DOC` e `IKALI_TEST_OPPORTUNITY_DOC` para mapear CRM.
6. Criar `IKALI_TEST_TASK_DOC` e `IKALI_TEST_SCHEDULE_DOC` **sem envio real** se a UI permitir salvar rascunho/inativo.
7. Criar `IKALI_TEST_WEBHOOK_DOC` apontando para URL local/inofensiva somente se a UI permitir inativo.
8. Documentar cada modal, aba, validação obrigatória e efeito do save.

## 5. Critério para considerar documentação completa

- Cada menu documentado.
- Cada botão documentado com efeito esperado.
- Cada modal/formulário com campos, obrigatoriedade, valores padrão e riscos.
- Cada configuração global com impacto operacional.
- Cada automação com gatilho, destino e rollback/risco.
- APIs documentadas com endpoint, payload, campos e condição de uso.
- Lista final de dados `IKALI_TEST_*` criados e alterações feitas.

## 6. Observação de segurança

A documentação evita expor credenciais, tokens, números completos quando não necessário e payloads brutos. Para documentação final de produção, manter essa política: documentar nomes de campos e comportamento, não valores sensíveis.
