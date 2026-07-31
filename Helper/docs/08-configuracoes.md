# Configurações

Fonte: `https://help.resolv.chat/principal/configuracoes/`

Artigos encontrados: **4**

## Índice

- [Configurações](#configuracoes) — `https://help.resolv.chat/principal/configuracoes/`
- [Armazenamento Remoto de Arquivos](#armazenamento-remoto-de-arquivos) — `https://help.resolv.chat/principal/configuracoes/armazenamento-remoto-de-arquivos/`
- [Cloudflare R2](#cloudflare-r2) — `https://help.resolv.chat/principal/configuracoes/armazenamento-remoto-de-arquivos/cloudflare-r2/`
- [Hetzner Object Storage](#hetzner-object-storage) — `https://help.resolv.chat/principal/configuracoes/armazenamento-remoto-de-arquivos/hetzner-object-storage/`

## Configurações

- URL: `https://help.resolv.chat/principal/configuracoes/`
- Breadcrumb: `Principal > Configurações`
- ID: `20815`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

Configurações Sua sala de Comandos

### Conteúdo extraído

Configurações
Sua sala de Comandos

## Armazenamento Remoto de Arquivos

- URL: `https://help.resolv.chat/principal/configuracoes/armazenamento-remoto-de-arquivos/`
- Breadcrumb: `Principal > Configurações > Armazenamento Remoto de Arquivos`
- ID: `20827`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

🧩 Nossa plataforma mantem os arquivos em backup por alguns poucos dias, apagando-os para liberar espaço no armazenamento interno. Para que os arquivos se mantenham de modo permanente é preciso contratar um armazenamento externo e vincular à sua empresa. Integração com Object Storage Nosso sistema suporta integração com os seguintes serviços externos de armazenamento de […]

### Conteúdo extraído

🧩 Nossa plataforma mantem os arquivos em backup por alguns poucos dias, apagando-os para liberar espaço no armazenamento interno.
Para que os arquivos se mantenham de modo permanente é preciso contratar um armazenamento externo e vincular à sua empresa.
Integração com Object Storage
Nosso sistema suporta integração com os seguintes serviços externos de armazenamento de objetos:
➡️ Amazon Web Services S3 (Simple Storage Service)
➡️ Cloudflare R2
➡️ MinIO
➡️ Hetzner Object Storage
Como integrar um armazenamento externo
✅ Escolha um provedor de armazenamento de objetos.
✅ Crie Buckets na plataforma escolhida. Eles atuam como containers (semelhantes a pastas) sendo essenciais para organização eficiente dos seus dados.
✅ Com os buckets criados, gere as API Keys (chaves de acesso) . Essas credenciais criptografadas garantem a segurança e permissão necessária para que nossa plataforma estabeleça uma conexão segura com os buckets.

## Cloudflare R2

- URL: `https://help.resolv.chat/principal/configuracoes/armazenamento-remoto-de-arquivos/cloudflare-r2/`
- Breadcrumb: `Principal > Configurações > Armazenamento Remoto de Arquivos > Cloudflare R2`
- ID: `25831`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

Link para contratar a Cloudflare R2: https://www.cloudflare.com Resumo Prático (Consulta Rápida) ➡️ Crie um Bucket e seu domínio. ➡️ Gere as Credenciais. ➡️ Vincule o bucket e as credenciais dentro de nossa plataforma em “Configurações” > “Armazenamento Remoto de Arquivos“. Criar um Bucket Buckets atuam como containers (semelhantes a pastas) sendo essenciais para organização eficiente […]

### Conteúdo extraído

Link para contratar a Cloudflare R2:
https://www.cloudflare.com
Resumo Prático (Consulta Rápida)
➡️ Crie um Bucket e seu domínio.
➡️ Gere as Credenciais .
➡️ Vincule o bucket e as credenciais dentro de nossa plataforma em “ Configurações ” > “ Armazenamento Remoto de Arquivos “.
Criar um Bucket
Buckets atuam como containers (semelhantes a pastas) sendo essenciais para organização eficiente dos seus dados.
⚡ Logado em sua conta da Cloudflare , acesse o menu
Build Storage & Databases R2 Object Storage Overview Create Bucket
⚡ Escolha um Nome para seu bucket.
Criar um Domínio para o Bucket
Clique no Bucket criado, na aba “ Settings “, clique no botão “ + Add ” da seção Custom Domains.
Adicione (ou crie) um subdomínio para esse bucket.
Criar uma Credencial
Agora vamos gerar as API Keys , que são chaves criptografadas que permitem a conexão segura da nossa plataforma com esses buckets.
⚡ Dentro do Manage da seção Account Details , clique em “ Create Account API Token “.
Defina o nome do Token, e a opção “ Object Read & Write ” antes de criar seu token.
Com as keys geradas é importante copiá-las em local seguro, pois não será possível copiar novamente no futuro.
Copie a Access Key
Copie a Secret Key
Copie também sua URL S3 API
Integrar o armazenamento externo
⚡ Em nossa plataforma, acesse o menu
Configurações Armazenamento Remoto de Arquivos
para vincular a Empresa a esse Bucket .
Copie e cole as informações de seu Bucket nos respectivos campos:
➡️ R2 URL: cole a URL do Custom Domain que você criou em seu bucket.
➡️ Minio URL / S3 Custom Api URL: cole a URL S3 API da sua conta
➡️ Nome do Bucket: mesmo nome definido em seu bucket
➡️ S3 Key: cole a “Access Key” copiada na credencial gerada anteriormente em seu bucket.
➡️ S3 Secret: cole a “Secret Key” copiada na credencial gerada anteriormente em seu bucket.
📌 Pronto!
A partir de agora, todos arquivos recebidos em nossa plataforma serão enviados para o seu bucket após alguns minutos.
É importante confirmar se tudo está funcionando corretamente .
Acesse seu bucket e verifique se os arquivos estão sendo sincronizados (backup).

## Hetzner Object Storage

- URL: `https://help.resolv.chat/principal/configuracoes/armazenamento-remoto-de-arquivos/hetzner-object-storage/`
- Breadcrumb: `Principal > Configurações > Armazenamento Remoto de Arquivos > Hetzner Object Storage`
- ID: `20861`
- Modificado: `2026-07-06T15:30:10`

### Resumo / excerpt

Link para contratar o Object Storage da Hetzner: https://www.hetzner.com/storage/object-storage/ Resumo Prático (Consulta Rápida) ➡️ Crie um Bucket. ➡️ Gere as Credenciais. ➡️ Vincule o bucket e as credenciais dentro de nossa plataforma em “Configurações” > “Armazenamento Remoto de Arquivos“. Criar um Bucket Buckets atuam como containers (semelhantes a pastas) sendo essenciais para organização eficiente dos […]

### Conteúdo extraído

Link para contratar o Object Storage da Hetzner:
https://www.hetzner.com/storage/object-storage/
Resumo Prático (Consulta Rápida)
➡️ Crie um Bucket .
➡️ Gere as Credenciais .
➡️ Vincule o bucket e as credenciais dentro de nossa plataforma em “ Configurações ” > “ Armazenamento Remoto de Arquivos “.
Criar um Bucket
Buckets atuam como containers (semelhantes a pastas) sendo essenciais para organização eficiente dos seus dados.
⚡ Logado em sua conta da Hetzner , acesse o menu
Object Storage Create Bucket
⚡ Escolha um Nome para seu bucket e defina a visibilidade como Pública .
Agora você tem um bucket cadastrado. Clique nele para criar uma credencial.
Criar uma Credencial
Agora vamos gerar as API Keys , que são chaves criptografadas que permitem a conexão segura da nossa plataforma com esses buckets.
⚡ Dentro do bucket clique em “ Manage Credentials “
⚡ Na nova página clique em “ Generate Credentials “
Na nova janela aberta, digite uma “descrição” para sua credencial, que servirá apenas para sua referência.
Clique em Generate credentials para gerar as keys.
Com as keys geradas é importante copiá-las em local seguro, pois não será possível copiar novamente no futuro.
Copie a Access Key
Copie a Secret Key
Integrar o armazenamento externo
⚡ Em nossa plataforma, acesse o menu
Configurações Armazenamento Remoto de Arquivos
para vincular a Empresa a esse Bucket .
Copie e cole as informações de seu Bucket nos respectivos campos:
➡️ Minio URL / S3 Custom Api URL: cole o link do seu bucket
( importante : coloque o https:// na frente da url)
➡️ Nome do Bucket: mesmo nome definido em seu bucket
➡️ S3 Key: cole a “Access Key” copiada na credencial gerada anteriormente em seu bucket.
➡️ S3 Secret: cole a “Secret Key” copiada na credencial gerada anteriormente em seu bucket.
📌 Pronto!
A partir de agora, todos arquivos recebidos em nossa plataforma serão enviados para o seu bucket após alguns minutos.
É importante confirmar se tudo está funcionando corretamente .
Acesse seu bucket e verifique se os arquivos estão sendo sincronizados (backup).
