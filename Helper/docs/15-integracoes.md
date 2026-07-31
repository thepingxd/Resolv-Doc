# Integrações

Fonte: `https://help.resolv.chat/principal/integracoes/`

Artigos encontrados: **6**

## Índice

- [Integrações](#integracoes) — `https://help.resolv.chat/principal/integracoes/`
- [Access Token Meta](#access-token-meta) — `https://help.resolv.chat/principal/integracoes/access-token-meta/`
- [n8n via Flowbuilder](#n8n-via-flowbuilder) — `https://help.resolv.chat/principal/integracoes/n8n-via-flowbuilder/`
- [n8n via Webhook](#n8n-via-webhook) — `https://help.resolv.chat/principal/integracoes/n8n-via-webhook/`
- [Token da Conexão](#token-da-conexao) — `https://help.resolv.chat/principal/integracoes/token-da-conexao/`
- [Token OpenAI](#token-openai) — `https://help.resolv.chat/principal/integracoes/token-openai/`

## Integrações

- URL: `https://help.resolv.chat/principal/integracoes/`
- Breadcrumb: `Principal > Integrações`
- ID: `22176`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

Integrações Sincronizando outros sistemas Nossa plataforma é altamente versátil e pode ser integrada a diversos sistemas por meio de credenciais – informações utilizadas para identificar e autenticar usuários ou sistemas em APIs e plataformas de terceiros. Elas funcionam como uma “chave” que valida se o usuário ou sistema tem permissão para acessar determinados recursos. Cada […]

### Conteúdo extraído

Integrações
Sincronizando outros sistemas
Nossa plataforma é altamente versátil e pode ser integrada a diversos sistemas por meio de credenciais – informações utilizadas para identificar e autenticar usuários ou sistemas em APIs e plataformas de terceiros.
Elas funcionam como uma “ chave ” que valida se o usuário ou sistema tem permissão para acessar determinados recursos.
Cada sistema utiliza um tipo específico de credencial, sendo que os mais comuns o “ Token “, “ API Token ” e “ API Key “.

## Access Token Meta

- URL: `https://help.resolv.chat/principal/integracoes/access-token-meta/`
- Breadcrumb: `Principal > Integrações > Access Token Meta`
- ID: `22139`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

🔑 O Access Token da Meta (Facebook) é uma credencial de autenticação usada para permitir que aplicações ou sistemas se comuniquem com a Meta de forma segura e autorizada. Em nosso sistema, utilizaremos o Access Token da Meta para chamar a API de Eventos da Meta (API de Conversão), com o objetivo de registrar eventos de […]

### Conteúdo extraído

🔑 O Access Token da Meta (Facebook) é uma credencial de autenticação usada para permitir que aplicações ou sistemas se comuniquem com a Meta de forma segura e autorizada.
Em nosso sistema, utilizaremos o Access Token da Meta para chamar a API de Eventos da Meta (API de Conversão), com o objetivo de registrar eventos de conversão no pixel .
Como conseguir o Access Token da Meta
1️⃣ Em seu Gerenciador de Anúncios da Meta, acesse o menu
Gerenciador de Eventos
2️⃣ Na Conta de Anúncio desejada, acesse o menu
Fontes de Dados
3️⃣ Selecione o nome de um de seus dados (pixel) (se necessário vá antes em “+ Conectar dados”). Dica: abaixo do nome você pode pegar o número de Identificação (ID) do seu pixel .
4️⃣ Siga para a aba Configurações
5️⃣ Em Configurar Integração direta , selecione a opção “Configurar com a Dataset Quality API” e gerar seu Access Token.
Guarde seu token para utilizar no Pixel Meta dentro de nossa plataforma!
Como configurar um Pixel da Meta em nosso sistema
O Pixel da Meta em nosso sistema pode ser configurado em uma Tag ou em um bloco do Flowbuilder.
➡️ Access Token: seu token da Meta.
➡️ Pixel ID: o ID (identificador) do seu pixel.
➡️ Nome do Evento: deve ser digitado exatamente igual a documentação da Meta: Leads , CompleteRegistration , AddToWishlist , AddToCart , Purchase , por exemplo. (documentação completa em https://developers.facebook.com/docs/meta-pixel/reference )
➡️ Custom Data: json das propriedades do evento. Consulte a documentação para saber os campos opcionais e obrigatórios.
No evento Purchase é obrigatório “currency” e “value”. Veja um exemplo:
{
"value": 115.00,
"currency": "BRL"
}
➡️ Source: indica o local que o evento está sendo enviando. Webiste, server, crm ou nesse caso poderia colocar o nome da nossa plataforma Resolv Chat.

## n8n via Flowbuilder

- URL: `https://help.resolv.chat/principal/integracoes/n8n-via-flowbuilder/`
- Breadcrumb: `Principal > Integrações > n8n via Flowbuilder`
- ID: `26653`
- Modificado: `2026-07-06T15:30:11`

### Resumo / excerpt

Integração n8n via FlowBuilter A integração com o N8N via Flowbuilder é feita com o bloco Http Request 🧩 Integração n8n via Flowbuilder (HTTP Request) permite que seu chatbot “converse” com o n8n em um momento específico do fluxo. Enquanto o Webhook é “passivo” (escuta tudo o que acontece), a Requisição HTTP no Flowbuilder é […]

### Conteúdo extraído

Integração n8n via FlowBuilter
A integração com o N8N via Flowbuilder é feita com o bloco Http Request
🧩 Integração n8n via Flowbuilder (HTTP Request) permite que seu chatbot “converse” com o n8n em um momento específico do fluxo.
Enquanto o Webhook é “passivo” (escuta tudo o que acontece), a Requisição HTTP no Flowbuilder é “ativa” e acontece num momento específico da conversa e aguarda uma resposta para continuar.
☑️ Consultas em Tempo Real: enviar um CPF ou Número de Pedido para o n8n analisar em sua programação e devolver o status direto na conversa.
Resumo Prático
➡️ Crie um Workflow no n8n.
➡️ Nesse workflow adicione um node de Webhook Trigger definindo HTTP Method POST.
➡️ Realize uma chamada HTTP Request a essa URL dentro do Flowbuilder. Se necessário aguarde a resposta do fluxo n8n e salve em um bloco de Variável .
Como integrar o n8n com nosso sistema
⚡ Passo 01 – Configurar um fluxo no n8n
Dentro do N8N, crie um Workflow e adicione o node Webhook Trigger, para definir uma URL que será ativado quando nossa plataforma enviar um webhook.
➡️ Utilize o HTTP Method Post
➡️ Em Path: defina uma URL personalizada e única.
➡️ Authentication: opcional, mas o padrão é None.
⚡ Passo 02 – Chamar o fluxo do n8n utilizando o Flowbuilder
No FlowBuilder utilize o bloco HTTP Request com o seguinte código (alterando para a URL correspondente):
// definir
let endpoint = "https://enderecoWebhookTrigger";
let method = "POST";
let payload = {
"number": "{{number}}",
"contactId": "{{contact_id}}",
"name": "{{name}}",
"firstName": "{{firstName}}",
"ticketId": "{{ticket_id}}",
"protocol": "{{protocol}}",
"queueId": "{{queue}}",
"userName": "{{user}}",
"connectionName": "{{connection}}",
"companyName": "{{name_company}}",
"backendURL": "{{backendURL}}",
"token": "{{connection_token}}",
"dataHora": "{{data_hora}}"
// apague ou insira outros payloads desejados aqui
};
// estrutura
try {
const response = await axios({
url: endpoint,
method: method,
headers: {
'Content-Type': 'application/json'
},
data: payload,
maxBodyLength: Infinity
});
return JSON.stringify(response.data, null, 2);
} catch (error) {
return "Algo deu errado: " + error.message;
}
⚡ Passo 03 – Aguardar Resposta (opcional)
Em seu n8n você pode configurar seu workflow para enviar uma resposta ao Flowbuilder.
Para isso, em seu node “ Webhook Trigger ” no campo Respond , escolha a opção Using ‘Respond to Webhook’ Node .
E no final do seu fluxo, adicione o node Respond to Webhook configurando os dados de resposta ao Flowbuilder.
Para salvar essa resposta, em seu Flowbuilder, após o bloco de HTTP Request que fez a requisição ao n8n, adicione um bloco de Variável .

## n8n via Webhook

- URL: `https://help.resolv.chat/principal/integracoes/n8n-via-webhook/`
- Breadcrumb: `Principal > Integrações > n8n via Webhook`
- ID: `22182`
- Modificado: `2026-07-06T15:30:11`

### Resumo / excerpt

Integração n8n via Webhook A integração com o N8N via Webhook pode acontecer através da Conexão, Fila ou Webhook Eventos 🧩 Conectar o n8n (Via Webhook) permite que você dispare automações complexas no n8n a partir de eventos que ocorrem em nosso sistema (ex: uma nova mensagem é recebida, um atendimento é encerrado, ou uma […]

### Conteúdo extraído

Integração n8n via Webhook
A integração com o N8N via Webhook pode acontecer através da Conexão, Fila ou Webhook Eventos
🧩 Conectar o n8n à Resolv Chat (Via Webhook) permite que você dispare automações complexas no n8n a partir de eventos que ocorrem em nosso sistema (ex: uma nova mensagem é recebida, um atendimento é encerrado, ou uma tag é adicionada).
Funciona assim: ao conectar um fluxo do n8n em nossa plataforma – via Conexão, Fila ou Webhook Eventos – toda vez que nosso sistema enviar um webhook (evento) esse fluxo do n8n será iniciado , assim como sua automação programada.
☑️ Automação de Eventos: enviar dados para outras ferramentas (CRM, planilhas, email marketing) no momento exato em que um evento acontece.
☑️ Inteligência Artificial: desenvolver uma IA conversacional capaz de receber e enviar mensagens.
☑️ Integração em Tempo Real: garantir que as informações da nossa plataforma para os seus fluxos externos, sem atrasos.
Resumo Prático
➡️ Crie um Workflow no n8n.
➡️ Nesse workflow adicione um node de Webhook Trigger definindo HTTP Method POST.
➡️ Copie a URL desse node dentro do campo “webhook” em uma Conexão, Fila ou Webhook Eventos em nossa plataforma.
Como integrar o n8n com nosso sistema
⚡ Passo 01 – Configurar um fluxo no n8n
Dentro do N8N, crie um Workflow e adicione o node Webhook Trigger, para definir uma URL que será ativado quando nossa plataforma enviar um webhook.
➡️ Utilize o HTTP Method Post
➡️ Em Path: defina uma URL personalizada e única.
➡️ Authentication: opcional, mas o padrão é None.
⚡ Passo 02 – Conectar o fluxo do n8n em nossa plataforma
Ainda no node do Webhook Trigger (n8n) , clique na aba Production URL e em seguida no link logo abaixo para Copiar a URL.
Conecte esse fluxo em uma Conexão, Fila ou Webhook Eventos dentro de nossa plataforma, colando a URL nos campos específicos.
◽ Para conectar o fluxo em uma Conexão , acesse
Conexões editar Integrações Webhook Principal ou Secundário
◽ Para conectar o fluxo em uma Fila , acesse
Filas & Chatbot editar URL do Webhook
◽ Para conectar o fluxo em um Webhook Eventos , acesse
Configurações seção Webhook | Eventos escolha o evento
⚡ Passo 03 – Responder via API (opcional)
Em seu fluxo n8n você pode opcionalmente utilizar nossas APIs para enviar comandos para nossa plataforma como responder um lead, alterar dados do ticket, contato, entre outras funcionalidades.
Para isso, utilize o node HTTP Request do n8n , usando os “Endpoints” de nossa biblioteca de API e o “Token da Conexão” desejada.

## Token da Conexão

- URL: `https://help.resolv.chat/principal/integracoes/token-da-conexao/`
- Breadcrumb: `Principal > Integrações > Token da Conexão`
- ID: `22102`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

🔑 O token da conexão funciona como uma chave exclusiva, permitindo que você acesse e gerencie uma conexão do nosso sistema (como WhatsApp) de fora da plataforma, por meio de nossas APIs, mesmo sem estar logado no sistema. Você cadastra um token único por conexão. Esse token serve como sua chave de acesso para acionar […]

### Conteúdo extraído

🔑 O token da conexão funciona como uma chave exclusiva , permitindo que você acesse e gerencie uma conexão do nosso sistema (como WhatsApp) de fora da plataforma, por meio de nossas APIs , mesmo sem estar logado no sistema.
Você cadastra um token único por conexão.
Esse token serve como sua chave de acesso para acionar a sua conexão via APIs.
Com o token, você pode criar integrações personalizadas, como: Enviar mensagens, arquivos, imagens
Realizar ações como adicionar contatos, atribuir tags, atualizar tickets, etc
Integrar com ferramentas externas (como bots, CRMs ou notificações automáticas).
Como adicionar um Token em uma conexão
Acesse o menu
Conexões editar campo Token
Na janela aberta da Conexão, procure pelo campo Token, e digite um token qualquer para essa conexão.
Pode ser como desejar, mas como sugestão, utilize algo que ajude a lembrar a conexão do token.
Por exemplo:
API.NOMEDACONEXAO.4f1c2ab8d12345678
Importante
O Token deve ser único para cada conexão. Não utilize o mesmo token para mais de uma conexão!

## Token OpenAI

- URL: `https://help.resolv.chat/principal/integracoes/token-openai/`
- Breadcrumb: `Principal > Integrações > Token OpenAI`
- ID: `22123`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

🔑 O token da OpenAI é uma chave de acesso exclusiva que permite nosso sistema se comunicar com os serviços da OpenAI. Funciona como uma espécie de senha, permitindo o uso seguro e privado entre as plataformas. Essa integração é essencial para ativar as funcionalidades de inteligência artificial em nossa plataforma. Como criar um Token […]

### Conteúdo extraído

🔑 O token da OpenAI é uma chave de acesso exclusiva que permite nosso sistema se comunicar com os serviços da OpenAI. Funciona como uma espécie de senha, permitindo o uso seguro e privado entre as plataformas.
Essa integração é essencial para ativar as funcionalidades de inteligência artificial em nossa plataforma.
Como criar um Token da OPENAI
✅ Acesse o site da OpenAI: https://platform.openai.com
➡️ Faça um login na OpenAi (ou se cadastre antes caso não tenha um login)
➡️ Navegue até
Dashboard API Keys
➡️ Clique em
Create New Secrete Key
para gerar um novo token
➡️ Digite um nome qualquer para sua chave e clique em Criar (Create)
➡️ Copie o token gerado e mantenha-o em um local seguro
Como Integrar a OpenAI à nossa plataforma
Em nosso sistema, acesse o menu
Integrações
e configure os campos:
Token OpenAI
Coloque seu token OpenAI
Model OpenAi
O sistema já usa por padrão o modelo “whisper-1” para transcrição de áudio. Deixe vazio para manter o padrão, ou coloque o nome de outro modelo se desejar.
Idioma OpenAi
Deixe vazio para manter o padrão.
Boas Práticas para Gerenciar seu Token
➡️ Não compartilhe seu token com terceiros : Ele é único, dá acesso direto às funções na OpenAI, inclusive à parte financeira.
➡️ Regenere o token periodicamente : Caso suspeite de vazamentos ou uso indevido, gere um novo token no painel da OpenAI e substitua no local desejado.
➡️ Verifique os limites de uso : Tokens podem estar associados a custos, dependendo do volume de requisições feitas à API. Consulte sua conta na OpenAI para mais detalhes sobre tarifas.
