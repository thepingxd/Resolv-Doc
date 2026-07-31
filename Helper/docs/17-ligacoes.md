# Ligações

Fonte: `https://help.resolv.chat/principal/ligacoes/`

Artigos encontrados: **7**

## Índice

- [Ligações](#ligacoes) — `https://help.resolv.chat/principal/ligacoes/`
- [Entendendo PABX](#entendendo-pabx) — `https://help.resolv.chat/principal/ligacoes/entendendo-pabx/`
- [Entendendo VoIP](#entendendo-voip) — `https://help.resolv.chat/principal/ligacoes/entendendo-voip/`
- [PABX -> Ligação VoIP](#pabx-ligacao-voip) — `https://help.resolv.chat/principal/ligacoes/pabx-ligacao-voip/`
- [PABX -> Ramais](#pabx-ramais) — `https://help.resolv.chat/principal/ligacoes/pabx-ramais/`
- [PABX -> WhatsApp (QR Code)](#pabx-whatsapp-qr-code) — `https://help.resolv.chat/principal/ligacoes/pabx-ligacao-whatsapp-qr-code/`
- [PABX -> WhatsApp Oficial](#pabx-whatsapp-oficial) — `https://help.resolv.chat/principal/ligacoes/pabx-whatsapp-oficial/`

## Ligações

- URL: `https://help.resolv.chat/principal/ligacoes/`
- Breadcrumb: `Principal > Ligações`
- ID: `28850`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

Ligações Chamadas via Internet 🧩 A ligação por VoIP (Voice over Internet Protocol, ou Voz sobre IP) é a tecnologia que transforma o áudio da sua voz em dados digitais e os transmite através da internet. Ele substitui completamente os antigos cabos telefônicos de cobre por uma infraestrutura 100% digital, tornando a comunicação corporativa mais […]

### Conteúdo extraído

Ligações
Chamadas via Internet
🧩 A ligação por VoIP (Voice over Internet Protocol, ou Voz sobre IP) é a tecnologia que transforma o áudio da sua voz em dados digitais e os transmite através da internet. Ele substitui completamente os antigos cabos telefônicos de cobre por uma infraestrutura 100% digital, tornando a comunicação corporativa mais barata, moderna e livre de barreiras geográficas.
☑️ Redução de Custos: Ligações via internet e pacotes de minutos são significativamente mais baratos que a telefonia analógica tradicional.
☑️ Mobilidade Total: Atenda o ramal da sua empresa pelo computador, celular ou telefone de mesa em qualquer lugar do mundo que tenha internet.
☑️ Escalabilidade: Adicione novos números, ramais e filas de espera em minutos, sem precisar puxar cabos ou instalar centrais físicas nas paredes.

## Entendendo PABX

- URL: `https://help.resolv.chat/principal/ligacoes/entendendo-pabx/`
- Breadcrumb: `Principal > Ligações > Entendendo PABX`
- ID: `28958`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

🧩 O PABX (Private Automatic Branch Exchange) é o “cérebro” da telefonia da sua empresa. Antes de sair clicando e configurando o sistema, é fundamental entender a lógica de como as ligações entram, circulam e saem da sua plataforma. ☑️ Organização Lógica: Entenda o fluxo da chamada para nunca deixar um cliente “cair no vazio” […]

### Conteúdo extraído

🧩 O PABX (Private Automatic Branch Exchange) é o “cérebro” da telefonia da sua empresa. Antes de sair clicando e configurando o sistema, é fundamental entender a lógica de como as ligações entram, circulam e saem da sua plataforma.
☑️ Organização Lógica: Entenda o fluxo da chamada para nunca deixar um cliente “cair no vazio” quando ligar para você.
☑️ Economia e Inovação: Crie rotas inteligentes usando números VoIP tradicionais ou até mesmo WhatsApp direto na plataforma.
☑️ Segurança: Saiba como bloquear chamadas indesejadas e restringir para onde seus funcionários podem ligar.
Resumo Prático
➡️ O Tronco é a conexão com o mundo exterior (seja uma Operadora SIP ou o seu número de WhatsApp).
➡️ O Ramal é a linha individual de cada atendente da sua equipe.
➡️ A Rota de Entrada dita o que acontece quando alguém liga para a sua empresa.
➡️ A Rota de Saída dita por onde a ligação passa quando um atendente realiza uma chamada.
O Mapa Lógico do PABX
Para configurar qualquer PABX, você precisa dominar estes quatro elementos principais. Eles funcionam como “blocos” que se conectam.
⚡ TRONCO (A Porta para a Rua)
É a sua linha de comunicação com o mundo exterior. Tradicionalmente, é uma conexão fornecida por uma operadora de telefonia (SIP/VoIP). A grande inovação é que, no nosso sistema, o WhatsApp (API Oficial Cloud ou QR Code) também funciona como um Tronco!
◽ O que estamos configurando: A porta de entrada e saída das chamadas. Sem um tronco ativo, o PABX é um sistema fechado.
◽ Exemplo prático: Você pode ter um tronco VOIP, outro WhatsApp, e até mesmo mais de um desses com outros números.
⚡ RAMAL (O Telefone na Mesa)
É a extensão interna da sua empresa. É a conta que o atendente usa na plataforma (Perfil do Usuário), ou no aplicativo do computador (Softphone) ou no aparelho de mesa (Telefone IP).
◽ O que estamos configurando: O número de identificação do usuário.
◽ Exemplo prático: Ramal 200 para o Vendedor A, Ramal 201 para o Vendedor B. Os ramais podem atender e receber ligações externas, e podem conversar entre si também.
⚡ ROTA DE ENTRADA (A Recepcionista)
Também chamada de Inbound Route . É a regra que o PABX obedece no exato momento em que um Tronco recebe uma ligação externa.
◽ O que estamos configurando: O destino inicial do cliente. Se o cliente ligar, quem deve atender primeiro?
◽ Exemplo prático: Você cria uma regra dizendo: “Quando ligarem para o did/número X, mande a chamada para a URA (Menu de Voz) ou direciona direto para um ramal.
⚡ ROTA DE SAÍDA (O Porteiro / Segurança)
Também chamada de Outbound Route . É a regra que o PABX obedece quando o atendente tenta ligar para um cliente.
◽ O que estamos configurando: As permissões e a escolha inteligente de qual Tronco usar para fazer aquela ligação, visando economia e segurança.
◽ Exemplo prático: Você cria regras de discagem, formatação de números, backup de troncos, entre outros.”
❔
Dúvidas
Comuns
Qual é a ordem correta para começar a configurar um PABX do zero? Existe uma ordem lógica universal:
1º Crie os Ramais (para ter quem atenda).
2º Configure os Troncos (para ter conexão com o mundo).
3º Crie as Rotas de Saída e Entrada (para ligar os ramais aos troncos).
Posso ter um PABX só com ramais e sem tronco? Sim. Funciona como um intercomunicador interno. Ideal para hospitais, hotéis ou fábricas grandes onde os funcionários precisam se falar rapidamente e de graça, mas não precisam ligar para clientes na rua.
O que é a URA nessa história? A URA (Atendimento Automático) é um “destino” interno. Quando a ligação vem do Tronco, a Rota de Entrada geralmente joga o cliente na URA, e a URA distribui para os Ramais.

## Entendendo VoIP

- URL: `https://help.resolv.chat/principal/ligacoes/entendendo-voip/`
- Breadcrumb: `Principal > Ligações > Entendendo VoIP`
- ID: `28852`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

🧩 O VoIP (Voice over Internet Protocol, ou Voz sobre IP) é a tecnologia utilizada para conversas de voz via internet. Sendo possível, juntamente com um PABX digital, criar URAs, Ramais e Grupos. Vamos conhecer um pouco sobre esse universo. Resumo Prático ➡️ VoIP: A tecnologia base (A transmissão da voz pela internet). ➡️ PABX […]

### Conteúdo extraído

🧩 O VoIP (Voice over Internet Protocol, ou Voz sobre IP) é a tecnologia utilizada para conversas de voz via internet.
Sendo possível, juntamente com um PABX digital, criar URAs, Ramais e Grupos. Vamos conhecer um pouco sobre esse universo.
Resumo Prático
➡️ VoIP: A tecnologia base (A transmissão da voz pela internet).
➡️ PABX Virtual: O “cérebro” da operação (Gerencia ramais, filas e a URA).
➡️ DID: O seu número virtual (A porta de entrada do cliente).
➡️ SIP: O “idioma” (Protocolo que os aparelhos usam para se conectar).
O Dicionário da Telefonia em Nuvem
Para entender como tudo se conecta, é preciso conhecer os quatro pilares da telefonia digital.
1. O CÉREBRO: PABX EM NUVEM (Cloud PBX)
Na telefonia antiga, o PABX era aquela caixa de metal cheia de fios pregada na parede da empresa que distribuía os ramais.
O PABX Virtual faz exatamente a mesma coisa, mas é um software hospedado em servidores na internet.
É nele que você cria a URA (Atendimento Automático: “Pressione 1 para Vendas” ), configura filas de espera, grava ligações e define regras de horário de atendimento.
2. O NÚMERO: DID (Direct Inward Dialing)
O DID é o que chamamos de “Número Virtual”.
Para o seu cliente, ele é um número de telefone fixo ou móvel completamente normal.
A diferença é que, quando o cliente liga para esse número, a chamada não vai para um poste da rua, ela viaja pela internet e “toca” diretamente no seu PABX em Nuvem.
3. A LINGUAGEM E ROTA: SIP e TRONCO SIP
SIP (Session Initiation Protocol) é a tecnologia que cria, gerencia e encerra a chamada de voz digital.
Protocolo SIP: Pense nele como o idioma padrão da telefonia digital. É assim que o seu computador “fala” com o servidor.
Tronco SIP (SIP Trunk): É a sua “linha telefônica” virtual. É o serviço contratado de uma operadora VoIP que conecta o seu PABX à rede mundial de telefonia, permitindo que você faça ligações para celulares e telefones normais, e não apenas pela internet.
4. OS APARELHOS: SOFTPHONE vs TELEFONE IP
Para fazer a ligação, você precisa de um “aparelho” na ponta, que serão os ramais dessa linha.
Softphone: É um aplicativo instalado no seu computador ou celular (ex: Zoiper, MicroSIP, WebRTC). Você usa um fone de ouvido para falar, dispensando a necessidade de comprar aparelhos físicos.
Telefone IP: É um telefone de mesa físico, mas em vez de se conectar na tomada de telefone antiga (RJ11), ele se conecta na sua rede de internet (cabo de rede RJ45 ou Wi-Fi).
❔
Dúvidas
Comuns
Preciso de uma internet muito rápida para usar VoIP? A velocidade (Megas) não é o mais importante, mas sim a estabilidade (Latência/Ping e Jitter). Uma chamada de voz consome pouquíssima banda (cerca de 100 kbps), mas se a sua internet oscilar ou perder pacotes, a voz ficará “robótica” ou com cortes.
Posso portar meu número fixo atual para o VoIP? Sim! O processo de portabilidade numérica funciona da mesma forma. Você pode pegar seu número analógico da operadora tradicional e portá-lo para uma operadora VoIP, transformando-o em um número digital (DID). Mas você pode contratar números digitais também.
Posso usar meu número WhatsApp como VoIP na plataforma? Sim, é possível utilizar ligações whatsapp no sistema.
✖️
Erros
Comuns
Usar Wi-Fi Instável no Atendimento: Conectar o computador do atendente via Wi-Fi longe do roteador. Como o VoIP é sensível a oscilações, a voz pode picotar.
Solução: Para quem atende chamadas o dia todo, o ideal é usar o computador conectado via cabo de rede (Ethernet) .
Ignorar a configuração “SIP ALG” no roteador: A grande maioria dos roteadores de provedores de internet vem com uma função chamada “SIP ALG” ativada. Ironicamente, ela costuma bloquear ou corromper pacotes de voz.
Sintoma: A ligação conecta, o tempo corre, mas você não ouve o cliente (ou vice-versa), ou a chamada cai em 30 segundos cravados. É preciso acessar o roteador e desativar o SIP ALG.
Esquecer a regra de discagem da Operadora: Ao usar um Tronco SIP, o usuário tenta discar como se estivesse em uma linha analógica local (digitando apenas os 8 ou 9 dígitos). No VoIP, é quase sempre necessário enviar a chamada no formato completo (Ex: DDD + Número ou 0 + Operadora + DDD + Número), senão a ligação não completa.

## PABX -> Ligação VoIP

- URL: `https://help.resolv.chat/principal/ligacoes/pabx-ligacao-voip/`
- Breadcrumb: `Principal > Ligações > PABX -> Ligação VoIP`
- ID: `29081`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

🧩 A Integração de um Tronco VoIP permite que a sua empresa receba e faça ligações telefônicas normais (para telefones fixos e celulares comuns) utilizando a internet, através de uma operadora SIP (como BRDID, Vono, Locaweb, etc.). Ao configurar este tronco, os seus atendentes poderão ligar para qualquer número no Brasil diretamente pela tela da […]

### Conteúdo extraído

🧩 A Integração de um Tronco VoIP permite que a sua empresa receba e faça ligações telefônicas normais (para telefones fixos e celulares comuns) utilizando a internet, através de uma operadora SIP (como BRDID, Vono, Locaweb, etc.). Ao configurar este tronco, os seus atendentes poderão ligar para qualquer número no Brasil diretamente pela tela da nossa plataforma.
☑️ Telefonia Convencional: Faça e receba chamadas de e para telefones fixos ou celulares em qualquer lugar do mundo.
☑️ Gestão Integrada: toda chamada passa pelo PABX e pode ser atendido pelo painel WebRTC da nossa plataforma.
Resumo Prático
➡️ (PABX): Crie um novo Tronco e insira as credenciais fornecidas pela sua Operadora VoIP.
➡️ (PABX): Crie uma Rota de Entrada para definir onde vai tocar quando um cliente ligar para o seu número.
➡️ (PABX): Crie uma Rota de Saída para permitir que seus ramais liguem para clientes usando essa operadora.
⚠️ Pré-requisito
É recomendável que você já tenha previamente configurado os Ramais de sua equipe em seu PABX e na plataforma.
⚡ 1. CRIANDO O TRONCO (A Conexão com a Operadora)
Em seu PABX acesse a área de Troncos e adicione um novo.
🔘 Nome: Ex: “Tronco Voip”.
🔘 Provedor: nome da sua operadora (ex: “BRDID”).
🔘 Credenciais (O Segredo):
🎯 Preencha os campos Host, Porta, Usuário e Senha exatamente com os dados que você copiou do Provedor SIP . (Porta geralmente 5060).
🔘 Tipo: Selecione PJSIP .
🔘 Direção: Selecione Ambos.
🔘 Codecs: Digite opus,ulaw,alaw
🔘 Transporte: Selecione UDP (padrão) .
⚡ 2. ROTA DE ENTRADA (para receber chamadas)
Em seu PABX acesse a área de Rotas de Entrada para dizer ao sistema o que fazer quando o número tocar.
🔘 Nome: Ex: “Rota de Entrada VoIP”.
🔘 Número DID: Insira o número DID da operadora. Dica : Se digitar s , essa rota servirá como rota padrão para capturar qualquer chamada que chegar nesse tronco .
🔘 Tronco: Selecione o “Tronco VoIP” que você acabou de criar.
🔘 Tipo Destino: Escolha para onde a chamada vai. Pode ser Ramal, URA, etc.
⚡ 3. ROTA DE SAÍDA ( para realizar chamadas )
Em seu PABX acesse a área de Rotas de Saída .
🔘 Nome: Ex: “Rota de Saída VoIP”.
🔘 Pattern (Padrão): Defina o prefixo de discagem desse número. (ex: _1.)
🔘 Prefix: Determina a quantidade de dígito inicial que será suprimida do número discado.
No caso do VOIP temos que tirar o DDD (no caso do Brasil são 2 dígitos) e também o(s) dígito(s) do Pattern. Então:
Digite 3 se o seu Pattern for de _1. a _9.
Digite 4 se o seu seu Pattern for de _10. a _99.
Digite 5 se o seu seu Pattern for de _100. a _999.
… e assim sucessivamente.
🔘 Formato do Número: Escolha a regra de formatação: DDD + 9º digito (garante 9 em celular, sem cod. país) .
🔘 Tronco Principal: Selecione o “Tronco Voip”.
❔
Dúvidas
Comuns
Posso ter mais de um Tronco VoIP? Sim! Você pode ter um tronco da Operadora A para ligar para fixo (mais barato) e um da Operadora B para ligar para celular. Para isso, basta criar duas Rotas de Saída com Patterns diferentes (ex: _2. para a primeira e _3. para a segunda).
Preciso colocar “Ambos” na direção do tronco? Geralmente sim, se for um número principal. Mas se você contratou um pacote de telefonia na operadora apenas para disparar ligações (sem receber), você pode configurar a direção como “Saída”.
✖️
Erros
Comuns
Errar o Host ou a Senha: É o motivo mais comum para o tronco não ficar “Online” no Status SIP. Copie e cole os dados fornecidos pela sua operadora SIP com cuidado, garantindo que não há espaços em branco sobrando no início ou no final.
Formato de Número Inválido: Algumas operadoras exigem que o número seja enviado com o código do país (55), outras exigem apenas o DDD (ex: 11).

## PABX -> Ramais

- URL: `https://help.resolv.chat/principal/ligacoes/pabx-ramais/`
- Breadcrumb: `Principal > Ligações > PABX -> Ramais`
- ID: `29053`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

🧩 O Ramal é a linha telefônica individual de cada membro da sua equipe. Para que o seu atendente consiga fazer e receber ligações diretamente pela tela do computador (usando o fone de ouvido), precisamos criar essa “conta” no PABX e depois vinculá-la ao perfil dele dentro da nossa plataforma. ☑️ Atendimento Integrado: O atendente […]

### Conteúdo extraído

🧩 O Ramal é a linha telefônica individual de cada membro da sua equipe. Para que o seu atendente consiga fazer e receber ligações diretamente pela tela do computador (usando o fone de ouvido), precisamos criar essa “conta” no PABX e depois vinculá-la ao perfil dele dentro da nossa plataforma.
☑️ Atendimento Integrado: O atendente usa a nossa plataforma para fazer ligação por voz.
☑️ Organização: Cada atendente tem seu próprio número interno (ramal), permitindo transferências de chamadas entre a equipe.
Resumo Prático
➡️ (PABX): crie um Ramal com o Transport WSS – WebRTC.
➡️ (Plataforma): Acesse o menu Equipe para configurar cada atendente a um ramal.
Configurando a Estrutura do PABX
⚡ CRIANDO O RAMAL (Quem vai atender)
Em seu
PABX
acesse a área de Ramais e adicione um Novo Ramal.
(Crie um ramal para cada atendente.)
🔘 Número e Nome: Defina o número (ex: 260001) e o Nome (ex: Recepção).
🔘 Senha SIP: Crie uma senha forte, mas sem usar caracteres especiais.
🔘 Transport: Como o atendente vai usar a nossa plataforma, selecione WSS – WebRTC (Navegador) .
🔘 Codecs: opus,ulaw,alaw
⚡ CONFIGURE O RAMAL NA PLATAFORMA
Em nossa plataforma, acesse o menu
Equipe
e configure os ramais desejados para cada atendente.
🔘 Chamadas: Realizar e Receber Chamadas.
🔘 SIP URI: sip:260001@pabx.ligacaonozap.com
(substitua o 260001 pelo ramal desejado e configurado no PABX)
🔘 SIP PASS: Cole a senha definida no ramal do PABX em questão.
🔘 Servido SIP WSS: wss://pabx.ligacaonozap.com:8089/ws
❔
Dúvidas
Comuns
Dois atendentes podem usar o mesmo ramal? Não. Cada usuário na plataforma precisa de um ramal exclusivo (ex: João usa o 260001, Maria usa o 260002).
O que é o “Transport WSS – WebRTC”? É a tecnologia que permite ao navegador de internet (Google Chrome, etc.) usar o microfone e o fone de ouvido para fazer chamadas sem precisar instalar nenhum programa adicional no computador.
Posso usar um aparelho de telefone físico (Telefone IP) na mesa? Pode, mas a configuração muda. Se for usar um aparelho físico, o “Transport” no PABX geralmente será UDP, e você configurará a SIP URI e Senha diretamente no aparelho (via IP), não no menu Equipe da plataforma.
✖️
Erros
Comuns
Não usar WebRTC no Ramal: Configurar o ramal do atendente como UDP no PABX. Se a equipe vai usar o painel da plataforma no navegador para falar, o ramal obrigatoriamente precisa estar configurado como WSS – WebRTC .
Senha com caracteres especiais: É o erro campeão que impede o telefone de registrar. O usuário coloca uma senha como Ramal@123! no PABX. O padrão WebRTC é sensível a esses símbolos e bloqueia o login do atendente na plataforma. Use apenas letras e números.
Errar a digitação da SIP URI: Esquecer de colocar o prefixo sip: antes do número, ou errar o domínio após o @. Se a URI não estiver perfeita (sip:ramal@dominio), a plataforma não consegue encontrar a central telefônica.

## PABX -> WhatsApp (QR Code)

- URL: `https://help.resolv.chat/principal/ligacoes/pabx-ligacao-whatsapp-qr-code/`
- Breadcrumb: `Principal > Ligações > PABX -> WhatsApp (QR Code)`
- ID: `28964`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

🧩 A Integração WhatsApp + PABX permite que o seu número de WhatsApp conectado via QR Code receba e realize chamadas através . ☑️ Isso significa que, se um cliente fizer uma chamada de voz ou áudio pelo WhatsApp, ela tocará também na plataforma. ☑️ E o atendente também poderá usar o sistema para ligar […]

### Conteúdo extraído

🧩 A Integração WhatsApp + PABX permite que o seu número de WhatsApp conectado via QR Code receba e realize chamadas através da Resolv Chat .
☑️ Isso significa que, se um cliente fizer uma chamada de voz ou áudio pelo WhatsApp, ela tocará também na plataforma.
☑️ E o atendente também poderá usar o sistema para ligar de volta para o cliente pela plataforma, sem precisar de aparelhos físicos.
Resumo Prático
➡️ Fase 1 (PABX): Acesse a opção “WhatsApp QR Code”, adicione um novo e copie a senha gerada.
➡️ Fase 2 (Plataforma): No menu Conexões , clique no ícone de telefone verde. Preencha o “Servidor SIP (Saída)” com a senha gerada no PABX e copie os dados gerados no “Listener SIP”.
➡️ Fase 3 (PABX): Crie um Tronco usando as credenciais do Listener.
➡️ (PABX): Crie a Rota de Saída para permitir que o ramal ligue para fora usando o WhatsApp.
⚠️ Pré-requisito
É recomendável que você já tenha previamente configurado os Ramais de sua equipe em seu PABX e na plataforma.
Integrando WhatsApp QR Code no PABX
⚡ 1 . ADICIONANDO O WHATSAPP (para receber chamadas)
Em seu PABX acesse o menu WhatsApp (QR Code) para adicionar um novo WhatsApp.
🔘 Defina um Nome e uma descrição qualquer.
🔘 Defina o Tipo de Destino para definir a Rota de Entrada desse WhatsApp.
🔘 Codecs: Digite opus,ulaw,alaw
Após salvar , o sistema irá gerar as:
◽ Credenciais SIP: um Username e uma Senha .
✍️ Ação: Copie essas informações, para colar na plataforma.
⚡ 2. CRIANDO A PONTE (PABX <-> Resolv Chat )
Em nossa plataforma, acesse o menu
Conexões
e localize ícone de Telefone (Verde) no rodapé da conexão para abrir a “Configuração SIP – Pro” de seu WhatsApp QR Code.
🔘 Status SIP: Ative a chave para habilitar o SIP nesta conexão.
SERVIDOR SIP (Saída)
🔘 Servidor SIP: pabx.ligacaonozap.com:5060
🔘 Usuário e Senha SIP:
🎯 cole o username e senha copiados do WhatsApp criado no PABX no passo 1.
🔲 Clique em Salvar
LISTENER SIP (Entrada)
🔲 Clique novamente no ícone de Telefone (Verde) no rodapé da conexão.
O sistema gerou automaticamente as credenciais que o seu PABX precisa para se conectar.
◽ Host (IP) e Porta, Usuário e Secret do Listener .
✍️ Ação: Copie essas informações, para colar no Tronco do PABX.
⚡ 3. CRIANDO O TRONCO (A Conexão com o WhatsApp)
Novamente em seu PABX acesse a área de Troncos e adicione um novo.
🔘 Nome: Ex: “Tronco WhatsApp QR Code”.
🔘 Provedor: Digite whatsapp.
🔘 Credenciais (O Segredo):
🎯 Preencha os campos Host, Porta, Usuário e Senha exatamente com os dados que você copiou do Listener SIP da conexão WhatsApp da nossa plataforma no Passo 2.
🔘 Tipo: Selecione PJSIP .
🔘 Direção: Selecione Ambos .
🔘 Codecs: Digite opus,ulaw,alaw
🔘 Transporte: Selecione UDP (padrão) .
⚡ 4. ROTA DE SAÍDA (para realizar chamadas)
Em seu PABX acesse a área de Rotas de Saída .
🔘 Pattern (Padrão): Defina o prefixo de discagem desse número. (ex: _2.)
🔘 Prefix: Determina a quantidade de dígito inicial que será suprimida do número discado.
Digite 1 se o seu Pattern for de _1. a _9.
Digite 2 se o seu seu Pattern for de _10. a _99.
Digite 3 se o seu seu Pattern for de _100. a _999.
… e assim sucessivamente.
🔘 Formato do Número: Escolha a regra de formatação: Nenhum (enviar como discado) .
🔘 Tronco Principal: Selecione o “Tronco WhatsApp”.
Em nossa plataforma, acesse o menu
Conexões Editar Integrações
e no campo Prefixo Voip digite o número definido em Pattern da Rota de Saída do PABX (em nosso exemplo: 2)
❔
Dúvidas
Comuns
Por que preciso de duas senhas (Saída e Listener)? Como o VoIP exige segurança máxima, criamos uma via de duas mãos: uma senha serve para o PABX ter permissão de acessar a plataforma, e a outra serve para a plataforma ter permissão de mandar a chamada para o PABX.
O cliente precisa ter internet boa para me ligar no WhatsApp? Sim. Como a chamada é via dados (WhatsApp), a qualidade do áudio na ponta do cliente depende do 4G ou Wi-Fi dele. Já na sua ponta (PABX), garantimos a estabilidade do servidor.
Posso atender a ligação de voz pelo celular físico? Se o PABX “puxar” a ligação para o sistema e o Ramal WebRTC atender, a chamada será tratada no computador do seu atendente.
✖️
Erros
Comuns
Inverter as senhas: Colar a senha do Listener dentro das configurações do Servidor de Saída. Lembre-se: “Saída” usa a senha gerada no PABX; “Entrada” (Listener) gera a senha que vai pro Tronco.

## PABX -> WhatsApp Oficial

- URL: `https://help.resolv.chat/principal/ligacoes/pabx-whatsapp-oficial/`
- Breadcrumb: `Principal > Ligações > PABX -> WhatsApp Oficial`
- ID: `29852`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

🧩 A Integração WhatsApp Oficial + PABX permite que o seu número de WhatsApp Oficial Cloud receba e realize chamadas através . ☑️ Isso significa que, se um cliente fizer uma chamada de voz ou áudio pelo WhatsApp, ela tocará também na plataforma. ☑️ E o atendente também poderá usar o sistema para ligar de […]

### Conteúdo extraído

🧩 A Integração WhatsApp Oficial + PABX permite que o seu número de WhatsApp Oficial Cloud receba e realize chamadas através da Resolv Chat .
☑️ Isso significa que, se um cliente fizer uma chamada de voz ou áudio pelo WhatsApp, ela tocará também na plataforma.
☑️ E o atendente também poderá usar o sistema para ligar de volta para o cliente pela plataforma, sem precisar de aparelhos físicos.
Resumo Prático
➡️ (Plataforma): No menu Conexões , clique no ícone de telefone verde. Ative o SIP e copie a senha gerada.
➡️ (PABX): Crie um novo Tronco e insira as credenciais fornecidas pela Meta.
➡️ (PABX): Crie um WhatsApp Cloud para configurar a Rota de Entrada .
➡️ (PABX): Crie a Rota de Saída para permitir que o ramal ligue para fora usando o WhatsApp Oficial.
⚠️ Pré-requisito
É recomendável que você já tenha previamente configurado os Ramais de sua equipe em seu PABX e na plataforma.
Integrando WhatsApp Oficial no PABX
⚡ 1. CRIANDO A PONTE (PABX <-> Resolv Chat )
Em nossa plataforma, acesse o menu
Conexões
e localize ícone de Telefone (Verde) no rodapé da conexão para abrir a “Gerenciador SIP” de seu WhatsApp Cloud.
Configuração do Servidor SIP : clique em Configurar.
Hostname do Servidor SIP: Digite pabx.ligacaonozap.com
Porta SIP: 5061
Marque a opção Habilitar chamadas de saída
Clique em Ativar SIP
Ação: Copie o Password (senha) para usar nos próximos passos.
⚡ 2. CRIANDO O TRONCO (A Conexão com a API Oficial)
Em seu PABX acesse a área de Troncos e adicione um novo.
🔘 Nome: Ex: “Tronco API Oficial”.
🔘 Provedor: Digite Meta (WhatsApp Cloud)
🔘 Credenciais (O Segredo):
Host : wa.meta.vc
Porta : 5061
Usuário SIP : número do whatsapp (somente número, sem + ou outro caractere especial).
Senha SIP : gerada pela API da Meta no passo 1.
🔘 Tipo: Selecione PJSIP .
🔘 Direção: Selecione Ambos .
🔘 Codecs: Digite opus
🔘 Transporte: Selecione TLS (seguro) .
🔘 Criptografia Mídia: Selecione SDES (SRTP) .
🔘 Habilite a opção Sem REGISTER.
⚡ 3 . ADICIONANDO O WHATSAPP (para receber chamadas)
Em seu PABX acesse o menu WhatsApp (Cloud) para adicionar um novo WhatsApp.
🔘 Digite o Número do WhatsApp (somente número, sem + ou outro caractere especial).
🔘 Digite a Senha SIP Meta gerada no passo 1.
🔘 Defina o Tipo de Destino para definir a Rota de Entrada desse WhatsApp.
⚡ 4. ROTA DE SAÍDA (para realizar chamadas)
Em seu PABX acesse a área de Rotas de Saída .
🔘 Nome: Ex: “Rota de Saída API Oficial”.
🔘 Pattern (Padrão): Defina o prefixo de discagem desse número. (ex: _3.)
🔘 Prefix: Determina a quantidade de dígito inicial que será suprimida do número discado.
Digite 1 se o seu Pattern for de _1. a _9.
Digite 2 se o seu seu Pattern for de _10. a _99.
Digite 3 se o seu seu Pattern for de _100. a _999.
… e assim sucessivamente.
🔘 Formato do Número: Escolha a regra de formatação: Nenhum (enviar como discado) .
🔘 Tronco Principal: Selecione o “Tronco API Oficial”.
Em nossa plataforma, acesse o menu
Conexões Editar Integrações
e no campo Prefixo Voip digite o número definido em Pattern da Rota de Saída do PABX (em nosso exemplo: 3)
❔
Dúvidas
Comuns
O cliente tem algum custo para me ligar por esse número Oficial? Não! Para o cliente final, o comportamento é exatamente igual ao de fazer uma chamada de voz tradicional pelo aplicativo do WhatsApp usando o Wi-Fi ou o 4G/5G dele.
Posso usar o mesmo prefixo de discagem (Pattern) que já uso na minha operadora VoIP? Não. Cada “Rota de Saída” precisa de um prefixo único para o PABX não se confundir. Se você já configurou o Padrão _2. para fazer ligações via operadora SIP, defina _3. ou _4. para as ligações via WhatsApp Oficial Cloud
✖️
Erros
Comuns
Digitar o número do WhatsApp com símbolos e espaços: Preencher o campo de “Usuário SIP” ou o cadastro do WhatsApp no PABX no formato +55 (11) 90000-0000. A Meta rejeitará a autenticação imediatamente. Você deve digitar apenas os números (Código do país + DDD + Número), por exemplo: 5511900000000.
Não marcar a caixa “Sem REGISTER”: Diferente de uma operadora VoIP tradicional, a arquitetura em nuvem da Meta não utiliza o protocolo de “registro constante”. Se você esquecer de habilitar a caixinha Sem REGISTER lá no final da configuração do Tronco (Passo 2), o seu PABX ficará tentando forçar um registro na Meta, e o tronco constará como falho ou “Offline”.
Errar a matemática do Prefixo (Strip): Configurar o Pattern como _3. mas esquecer de colocar o número 1 na regra de exclusão do Prefix. Se você não mandar o sistema cortar o 1º dígito, ele enviará o número do cliente para a Meta com o número 3 na frente (ex: 355119999…), invalidando o destino e derrubando a sua chamada de saída.
