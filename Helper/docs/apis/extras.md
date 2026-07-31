# APIs — Extras

Documentos nesta seção: **6**

## Índice

- **Extras** — Método: `—` — Endpoint/URL: `—`
- **API Enviar Status de Texto** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendTextStatus`
- **API Enviar Status de Imagem** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendImageStatus`
- **API Enviar Status de Vídeo** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendVideoStatus`
- **API Horário de Expediente** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/queue`
- **API Ligação (Somente Chamar)** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/callOffer`

## Extras

- URL: `https://help.resolv.chat/principal/apis/extras/`
- Breadcrumb: `Principal > APIs > Extras`
- ID: `17456`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Resumo / excerpt

I’m here to help! Just let me know what you need assistance with.

### Conteúdo integral extraído

_Sem conteúdo textual extraído._

## API Enviar Status de Texto

- URL: `https://help.resolv.chat/principal/apis/extras/api-enviar-status-de-texto/`
- Breadcrumb: `Principal > APIs > Extras > API Enviar Status de Texto`
- ID: `23921`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendTextStatus`
- Paths detectados:
  - `/api/messages/whatsmeow/sendTextStatus`
- Auth Bearer citada: `True`
- Campos JSON detectados: `backgroundcolor`, `body`, `color`, `font`

### Resumo / excerpt

🧩 Enviar status de texto. API: Pro Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/whatsmeow/sendTextStatus Método POST Autenticação Bearer {seutokenaqui} Payload { “body”: “Testando”, “color”: 4294967295, “backgroundcolor”: 4285408638, “font”: 10 } ➡️ “body”: Mensagem de texto. ➡️ “color”: Cor do texto. ➡️ “backgroundcolor”: Cor do fundo. ➡️ “font”: Tamanho da fonte. […]

### Conteúdo integral extraído

🧩 Enviar status de texto.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendTextStatus
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"body": "Testando",
"color": 4294967295,
"backgroundcolor": 4285408638,
"font": 10
}
➡️ “body”: Mensagem de texto.
➡️ “color”: Cor do texto.
➡️ “backgroundcolor”: Cor do fundo.
➡️ “font”: Tamanho da fonte.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendTextStatus',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"body": "Testando",
"color": 4294967295,
"backgroundcolor": 4285408638,
"font": 10
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Status de Imagem

- URL: `https://help.resolv.chat/principal/apis/extras/api-enviar-status-de-imagem/`
- Breadcrumb: `Principal > APIs > Extras > API Enviar Status de Imagem`
- ID: `23923`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendImageStatus`
- Paths detectados:
  - `/api/messages/whatsmeow/sendImageStatus`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`

### Resumo / excerpt

🧩 Enviar status de Imagem. API: Pro Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/whatsmeow/sendImageStatus Método POST Autenticação Bearer {seutokenaqui} Payload { “body”: “data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAABHNCSVQICAgIfAhkiAAAAAlwSFlzAAAApgAAAKYB3X3/OAAAABl0RVh0U29mdHdhcmUAd3d3Lmlua3NjYXBlLm9yZ5vuPBoAAANCSURBVEiJtZZPbBtFFMZ/M7ubXdtdb1xSFyeilBapySVU8h8OoFaooFSqiihIVIpQBKci6KEg9Q6H9kovIHoCIVQJJCKE1ENFjnAgcaSGC6rEnxBwA04Tx43t2FnvDAfjkNibxgHxnWb2e/u992bee7tCa00YFsffekFY+nUzFtjW0LrvjRXrCDIAaPLlW0nHL0SsZtVoaF98mLrx3pdhOqLtYPHChahZcYYO7KvPFxvRl5XPp1sN3adWiD1ZAqD6XYK1b/dvE5IWryTt2udLFedwc1+9kLp+vbbpoDh+6TklxBeAi9TL0taeWpdmZzQDry0AcO+jQ12RyohqqoYoo8RDwJrU+qXkjWtfi8Xxt58BdQuwQs9qC/afLwCw8tnQbqYAPsgxE1S6F3EAIXux2oQFKm0ihMsOF71dHYx+f3NND68ghCu1YIoePPQN1pGRABkJ6Bus96CutRZMydTl+TvuiRW1m3n0eDl0vRPcEysqdXn+jsQPsrHMquGeXEaY4Yk4wxWcY5V/9scqOMOVUFthatyTy8QyqwZ+kDURKoMWxNKr2EeqVKcTNOajqKoBgOE28U4tdQl5p5bwCw7BWquaZSzAPlwjlithJtp3pTImSqQRrb2Z8PHGigD4RZuNX6JYj6wj7O4TFLbCO/Mn/m8R+h6rYSUb3ekokRY6f/YukArN979jcW+V/S8g0eT/N3VN3kTqWbQ428m9/8k0P/1aIhF36PccEl6EhOcAUCrXKZXXWS3XKd2vc/TRBG9O5ELC17MmWubD2nKhUKZa26Ba2+D3P+4/MNCFwg59oWVeYhkzgN/JDR8deKBoD7Y+ljEjGZ0sosXVTvbc6RHirr2reNy1OXd6pJsQ+gqjk8VWFYmHrwBzW/n+uMPFiRwHB2I7ih8ciHFxIkd/3Omk5tCDV1t+2nNu5sxxpDFNx+huNhVT3/zMDz8usXC3ddaHBj1GHj/As08fwTS7Kt1HBTmyN29vdwAw+/wbwLVOJ3uAD1wi/dUH7Qei66PfyuRj4Ik9is+hglfbkbfR3cnZm7chlUWLdwmprtCohX4HUtlOcQjLYCu+fzGJH2QRKvP3UNz8bWk1qMxjGTOMThZ3kvgLI5AzFfo379UAAAAASUVORK5CYII=”, “caption”: “Teste” } ➡️ “body”: Imagem em base64. ➡️ “caption”: Legenda. APIUtilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração. ‘https:///api/messages/whatsmeow/sendImageStatus’, CURLOPT_RETURNTRANSFER => true, […]

### Conteúdo integral extraído

🧩 Enviar status de Imagem.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendImageStatus
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"body": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAABHNCSVQICAgIfAhkiAAAAAlwSFlzAAAApgAAAKYB3X3/OAAAABl0RVh0U29mdHdhcmUAd3d3Lmlua3NjYXBlLm9yZ5vuPBoAAANCSURBVEiJtZZPbBtFFMZ/M7ubXdtdb1xSFyeilBapySVU8h8OoFaooFSqiihIVIpQBKci6KEg9Q6H9kovIHoCIVQJJCKE1ENFjnAgcaSGC6rEnxBwA04Tx43t2FnvDAfjkNibxgHxnWb2e/u992bee7tCa00YFsffekFY+nUzFtjW0LrvjRXrCDIAaPLlW0nHL0SsZtVoaF98mLrx3pdhOqLtYPHChahZcYYO7KvPFxvRl5XPp1sN3adWiD1ZAqD6XYK1b/dvE5IWryTt2udLFedwc1+9kLp+vbbpoDh+6TklxBeAi9TL0taeWpdmZzQDry0AcO+jQ12RyohqqoYoo8RDwJrU+qXkjWtfi8Xxt58BdQuwQs9qC/afLwCw8tnQbqYAPsgxE1S6F3EAIXux2oQFKm0ihMsOF71dHYx+f3NND68ghCu1YIoePPQN1pGRABkJ6Bus96CutRZMydTl+TvuiRW1m3n0eDl0vRPcEysqdXn+jsQPsrHMquGeXEaY4Yk4wxWcY5V/9scqOMOVUFthatyTy8QyqwZ+kDURKoMWxNKr2EeqVKcTNOajqKoBgOE28U4tdQl5p5bwCw7BWquaZSzAPlwjlithJtp3pTImSqQRrb2Z8PHGigD4RZuNX6JYj6wj7O4TFLbCO/Mn/m8R+h6rYSUb3ekokRY6f/YukArN979jcW+V/S8g0eT/N3VN3kTqWbQ428m9/8k0P/1aIhF36PccEl6EhOcAUCrXKZXXWS3XKd2vc/TRBG9O5ELC17MmWubD2nKhUKZa26Ba2+D3P+4/MNCFwg59oWVeYhkzgN/JDR8deKBoD7Y+ljEjGZ0sosXVTvbc6RHirr2reNy1OXd6pJsQ+gqjk8VWFYmHrwBzW/n+uMPFiRwHB2I7ih8ciHFxIkd/3Omk5tCDV1t+2nNu5sxxpDFNx+huNhVT3/zMDz8usXC3ddaHBj1GHj/As08fwTS7Kt1HBTmyN29vdwAw+/wbwLVOJ3uAD1wi/dUH7Qei66PfyuRj4Ik9is+hglfbkbfR3cnZm7chlUWLdwmprtCohX4HUtlOcQjLYCu+fzGJH2QRKvP3UNz8bWk1qMxjGTOMThZ3kvgLI5AzFfo379UAAAAASUVORK5CYII=",
"caption": "Teste"
}
➡️ “body”: Imagem em base64.
➡️ “caption”: Legenda.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendImageStatus',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"body": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAABHNCSVQICAgIfAhkiAAAAAlwSFlzAAAApgAAAKYB3X3/OAAAABl0RVh0U29mdHdhcmUAd3d3Lmlua3NjYXBlLm9yZ5vuPBoAAANCSURBVEiJtZZPbBtFFMZ/M7ubXdtdb1xSFyeilBapySVU8h8OoFaooFSqiihIVIpQBKci6KEg9Q6H9kovIHoCIVQJJCKE1ENFjnAgcaSGC6rEnxBwA04Tx43t2FnvDAfjkNibxgHxnWb2e/u992bee7tCa00YFsffekFY+nUzFtjW0LrvjRXrCDIAaPLlW0nHL0SsZtVoaF98mLrx3pdhOqLtYPHChahZcYYO7KvPFxvRl5XPp1sN3adWiD1ZAqD6XYK1b/dvE5IWryTt2udLFedwc1+9kLp+vbbpoDh+6TklxBeAi9TL0taeWpdmZzQDry0AcO+jQ12RyohqqoYoo8RDwJrU+qXkjWtfi8Xxt58BdQuwQs9qC/afLwCw8tnQbqYAPsgxE1S6F3EAIXux2oQFKm0ihMsOF71dHYx+f3NND68ghCu1YIoePPQN1pGRABkJ6Bus96CutRZMydTl+TvuiRW1m3n0eDl0vRPcEysqdXn+jsQPsrHMquGeXEaY4Yk4wxWcY5V/9scqOMOVUFthatyTy8QyqwZ+kDURKoMWxNKr2EeqVKcTNOajqKoBgOE28U4tdQl5p5bwCw7BWquaZSzAPlwjlithJtp3pTImSqQRrb2Z8PHGigD4RZuNX6JYj6wj7O4TFLbCO/Mn/m8R+h6rYSUb3ekokRY6f/YukArN979jcW+V/S8g0eT/N3VN3kTqWbQ428m9/8k0P/1aIhF36PccEl6EhOcAUCrXKZXXWS3XKd2vc/TRBG9O5ELC17MmWubD2nKhUKZa26Ba2+D3P+4/MNCFwg59oWVeYhkzgN/JDR8deKBoD7Y+ljEjGZ0sosXVTvbc6RHirr2reNy1OXd6pJsQ+gqjk8VWFYmHrwBzW/n+uMPFiRwHB2I7ih8ciHFxIkd/3Omk5tCDV1t+2nNu5sxxpDFNx+huNhVT3/zMDz8usXC3ddaHBj1GHj/As08fwTS7Kt1HBTmyN29vdwAw+/wbwLVOJ3uAD1wi/dUH7Qei66PfyuRj4Ik9is+hglfbkbfR3cnZm7chlUWLdwmprtCohX4HUtlOcQjLYCu+fzGJH2QRKvP3UNz8bWk1qMxjGTOMThZ3kvgLI5AzFfo379UAAAAASUVORK5CYII=",
"caption": "Teste"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Status de Vídeo

- URL: `https://help.resolv.chat/principal/apis/extras/api-enviar-status-de-video/`
- Breadcrumb: `Principal > APIs > Extras > API Enviar Status de Vídeo`
- ID: `23925`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendVideoStatus`
- Paths detectados:
  - `/api/messages/whatsmeow/sendVideoStatus`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`

### Resumo / excerpt

🧩 Enviar status de vídeo. API: Pro Verifique aqui os Pré-Requisitos para utilizar APIs Endpoint https:///api/messages/whatsmeow/sendVideoStatus Método POST Autenticação Bearer {seutokenaqui} Payload { “body”: “data:video/mp4;base64,Akd9300…”, “caption”: “Teste” } ➡️ “body”: Vídeo em base64. ➡️ “caption”: Legenda. APIUtilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração. ‘https:///api/messages/whatsmeow/sendVideoStatus’, CURLOPT_RETURNTRANSFER => true, […]

### Conteúdo integral extraído

🧩 Enviar status de vídeo.
API : Pro
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/whatsmeow/sendVideoStatus
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"body": "data:video/mp4;base64,Akd9300...",
"caption": "Teste"
}
➡️ “body”: Vídeo em base64.
➡️ “caption”: Legenda.
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendVideoStatus',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"body": "data:video/mp4;base64,Akd9300...",
"caption": "Teste"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Horário de Expediente

- URL: `https://help.resolv.chat/principal/apis/extras/api-horario-de-expediente/`
- Breadcrumb: `Principal > APIs > Extras > API Horário de Expediente`
- ID: `17246`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/queue`
- Paths detectados:
  - `/api/queue`
- Auth Bearer citada: `True`
- Campos JSON detectados: `isOpen`, `queueId`

### Resumo / excerpt

The API “Baileys” verifies the operating hours of a queue. It returns “isOpen”: true during operating hours and “isOpen”: false outside operating hours. To utilize this API, make a POST request to the endpoint https://[apidoc_backendurl]/api/queue with the queue ID. Use cURL or integration libraries with HTTPS requests and provide the necessary headers and authorization token.

### Conteúdo integral extraído

🧩 Verifica o horário de expediente de uma fila.
Dentro do horário retorna "isOpen": true
Fora do horário retorna "isOpen": false
API: Todas
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/queue
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"queueId": 1
}
➡️ “queueId”: ID da fila
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/queue',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"queueId": 1
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Ligação (Somente Chamar)

- URL: `https://help.resolv.chat/principal/apis/extras/api-ligacao-somente-chamar/`
- Breadcrumb: `Principal > APIs > Extras > API Ligação (Somente Chamar)`
- ID: `17248`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/callOffer`
- Paths detectados:
  - `/api/messages/callOffer`
- Auth Bearer citada: `True`
- Campos JSON detectados: `number`

### Resumo / excerpt

The BaileysFaz API allows for initiating calls to a specified number by making a POST request to the endpoint: https://[apidoc_backendurl]/api/messages/callOffer. In order to utilize this API, HTTPS requests with tools like cURL or integration libraries should be made, including necessary headers and payload data.

### Conteúdo integral extraído

🧩 Faz ligação para o número definido, somente chamar.
API: Básica
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint
https://api.resolv.chat/api/messages/callOffer
Método
POST
Autenticação
Bearer {seutokenaqui}
Payload
{
"number": "5511956622626"
}
➡️ “number”: telefone do destinatário no formato ddi ddd numero (somente números).
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/callOffer',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511956622626"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
