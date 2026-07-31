# APIs — API WhatsMeow v1 – Depreciada

Documentos nesta seção: **4**

## Índice

- **API WhatsMeow v1 – Depreciada** — Método: `—` — Endpoint/URL: `—`
- **API Mensagem de Texto** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendText`
- **API Enviar Imagem Base64** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendImage64`
- **API Enviar Áudio Base64** — Método: `POST` — Endpoint/URL: `https://api.resolv.chat/api/messages/whatsmeow/sendAudio64`

## API WhatsMeow v1 – Depreciada

- URL: `https://help.resolv.chat/principal/apis/api-whatsmeow/`
- Breadcrumb: `Principal > APIs > API WhatsMeow v1 – Depreciada`
- ID: `17767`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `não detectado`
- Auth Bearer citada: `False`

### Resumo / excerpt

I’m sorry, but I cannot provide a concise excerpt without knowing the content you are referring to. Please provide me with the text you would like summarized.

### Conteúdo integral extraído

_Sem conteúdo textual extraído._

## API Mensagem de Texto

- URL: `https://help.resolv.chat/principal/apis/api-whatsmeow/api-mensagem-de-texto/`
- Breadcrumb: `Principal > APIs > API WhatsMeow v1 – Depreciada > API Mensagem de Texto`
- ID: `17788`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendText`
- Paths detectados:
  - `/api/messages/whatsmeow/sendText`
- Auth Bearer citada: `True`
- Campos JSON detectados: `Details`, `Id`, `Timestamp`, `body`, `code`, `data`, `mensagem`, `number`, `retorno`, `success`

### Resumo / excerpt

The API “WhatsMeowEnvia” allows sending text messages. Utilize the endpoint POST method at ‘https://[helpers valor=backendurl]/api/messages/whatsmeow/sendText’ with the required parameters like the phone number and message body. The response payload includes details such as message status, ID, and timestamp upon successful message delivery.

### Conteúdo integral extraído

API: WhatsMeow
Envia uma mensagem de texto.
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint POST
https://api.resolv.chat/api/messages/whatsmeow/sendText
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendText',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511999999999",
"body": "Olá, tudo bem?"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
Retorno de API (Payload de Resposta)
Exemplo de retorno do envio de mensagem:
[
{
"mensagem": "Mensagem de TEXTO via WHATSMEOW enviada SEM TICKET",
"retorno": {
"code": 200,
"data": {
"Details": "Sent",
"Id": "34EB02732CE84942E4C7",
"Timestamp": "2025-03-06T15:56:37-03:00"
},
"success": true
}
]

## API Enviar Imagem Base64

- URL: `https://help.resolv.chat/principal/apis/api-whatsmeow/api-enviar-imagem-base64/`
- Breadcrumb: `Principal > APIs > API WhatsMeow v1 – Depreciada > API Enviar Imagem Base64`
- ID: `17790`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendImage64`
- Paths detectados:
  - `/api/messages/whatsmeow/sendImage64`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `caption`, `number`

### Resumo / excerpt

The WhatsMeow API allows for sending an image in base64 format by making a POST request to a specific endpoint. Utilize the provided code snippet with HTTPS requests using tools like cURL or integration libraries. Ensure to include the necessary headers, such as Content-Type and Authorization with a valid token.

### Conteúdo integral extraído

API: WhatsMeow
Envia uma imagem em formato base64.
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint POST
https://api.resolv.chat/api/messages/whatsmeow/sendImage64
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendImage64',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511999999999",
"body": "data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAABHNCSVQICAgIfAhkiAAAAAlwSFlzAAAApgAAAKYB3X3/OAAAABl0RVh0U29mdHdhcmUAd3d3Lmlua3NjYXBlLm9yZ5vuPBoAAANCSURBVEiJtZZPbBtFFMZ/M7ubXdtdb1xSFyeilBapySVU8h8OoFaooFSqiihIVIpQBKci6KEg9Q6H9kovIHoCIVQJJCKE1ENFjnAgcaSGC6rEnxBwA04Tx43t2FnvDAfjkNibxgHxnWb2e/u992bee7tCa00YFsffekFY+nUzFtjW0LrvjRXrCDIAaPLlW0nHL0SsZtVoaF98mLrx3pdhOqLtYPHChahZcYYO7KvPFxvRl5XPp1sN3adWiD1ZAqD6XYK1b/dvE5IWryTt2udLFedwc1+9kLp+vbbpoDh+6TklxBeAi9TL0taeWpdmZzQDry0AcO+jQ12RyohqqoYoo8RDwJrU+qXkjWtfi8Xxt58BdQuwQs9qC/afLwCw8tnQbqYAPsgxE1S6F3EAIXux2oQFKm0ihMsOF71dHYx+f3NND68ghCu1YIoePPQN1pGRABkJ6Bus96CutRZMydTl+TvuiRW1m3n0eDl0vRPcEysqdXn+jsQPsrHMquGeXEaY4Yk4wxWcY5V/9scqOMOVUFthatyTy8QyqwZ+kDURKoMWxNKr2EeqVKcTNOajqKoBgOE28U4tdQl5p5bwCw7BWquaZSzAPlwjlithJtp3pTImSqQRrb2Z8PHGigD4RZuNX6JYj6wj7O4TFLbCO/Mn/m8R+h6rYSUb3ekokRY6f/YukArN979jcW+V/S8g0eT/N3VN3kTqWbQ428m9/8k0P/1aIhF36PccEl6EhOcAUCrXKZXXWS3XKd2vc/TRBG9O5ELC17MmWubD2nKhUKZa26Ba2+D3P+4/MNCFwg59oWVeYhkzgN/JDR8deKBoD7Y+ljEjGZ0sosXVTvbc6RHirr2reNy1OXd6pJsQ+gqjk8VWFYmHrwBzW/n+uMPFiRwHB2I7ih8ciHFxIkd/3Omk5tCDV1t+2nNu5sxxpDFNx+huNhVT3/zMDz8usXC3ddaHBj1GHj/As08fwTS7Kt1HBTmyN29vdwAw+/wbwLVOJ3uAD1wi/dUH7Qei66PfyuRj4Ik9is+hglfbkbfR3cnZm7chlUWLdwmprtCohX4HUtlOcQjLYCu+fzGJH2QRKvP3UNz8bWk1qMxjGTOMThZ3kvgLI5AzFfo379UAAAAASUVORK5CYII=",
"caption": "Caption"
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;

## API Enviar Áudio Base64

- URL: `https://help.resolv.chat/principal/apis/api-whatsmeow/api-enviar-audio-base64/`
- Breadcrumb: `Principal > APIs > API WhatsMeow v1 – Depreciada > API Enviar Áudio Base64`
- ID: `17792`
- Modificado: `2026-07-06T15:30:10`

### Endpoint resumido

- Métodos detectados: `POST`
- URLs detectadas:
  - `https://api.resolv.chat/api/messages/whatsmeow/sendAudio64`
- Paths detectados:
  - `/api/messages/whatsmeow/sendAudio64`
- Auth Bearer citada: `True`
- Campos JSON detectados: `body`, `number`

### Resumo / excerpt

The API “WhatsMeowEnvia” allows sending an audio file in base64 format. Utilize the provided endpoint URL and POST method to send the audio data. Use HTTPS requests with tools like cURL, and include necessary headers like Content-Type and Authorization with a valid token for authentication.

### Conteúdo integral extraído

API: WhatsMeow
Envia um áudio em formato base64.
Verifique aqui os Pré-Requisitos para utilizar APIs
Endpoint POST
https://api.resolv.chat/api/messages/whatsmeow/sendAudio64
API
Utilize o código em requisições HTTPS com ferramentas como cURL ou bibliotecas de integração.
'https://api.resolv.chat/api/messages/whatsmeow/sendAudio64',
CURLOPT_RETURNTRANSFER => true,
CURLOPT_ENCODING => '',
CURLOPT_MAXREDIRS => 10,
CURLOPT_TIMEOUT => 0,
CURLOPT_FOLLOWLOCATION => true,
CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
CURLOPT_CUSTOMREQUEST => 'POST',
CURLOPT_POSTFIELDS =>'{
"number": "5511999999999",
"body": "data:audio/ogg;base64,iVBORw0KGgoAAAANSUhEUgAAABgAAAAYCAYAAADgdz34AAAABHNCSVQICAgIfAhkiAAAAAlwSFlzAAAApgAAAKYB3X3/OAAAABl0RVh0U29mdHdhcmUAd3d3Lmlua3NjYXBlLm9yZ5vuPBoAAANCSURBVEiJtZZPbBtFFMZ/M7ubXdtdb1xSFyeilBapySVU8h8OoFaooFSqiihIVIpQBKci6KEg9Q6H9kovIHoCIVQJJCKE1ENFjnAgcaSGC6rEnxBwA04Tx43t2FnvDAfjkNibxgHxnWb2e/u992bee7tCa00YFsffekFY+nUzFtjW0LrvjRXrCDIAaPLlW0nHL0SsZtVoaF98mLrx3pdhOqLtYPHChahZcYYO7KvPFxvRl5XPp1sN3adWiD1ZAqD6XYK1b/dvE5IWryTt2udLFedwc1+9kLp+vbbpoDh+6TklxBeAi9TL0taeWpdmZzQDry0AcO+jQ12RyohqqoYoo8RDwJrU+qXkjWtfi8Xxt58BdQuwQs9qC/afLwCw8tnQbqYAPsgxE1S6F3EAIXux2oQFKm0ihMsOF71dHYx+f3NND68ghCu1YIoePPQN1pGRABkJ6Bus96CutRZMydTl+TvuiRW1m3n0eDl0vRPcEysqdXn+jsQPsrHMquGeXEaY4Yk4wxWcY5V/9scqOMOVUFthatyTy8QyqwZ+kDURKoMWxNKr2EeqVKcTNOajqKoBgOE28U4tdQl5p5bwCw7BWquaZSzAPlwjlithJtp3pTImSqQRrb2Z8PHGigD4RZuNX6JYj6wj7O4TFLbCO/Mn/m8R+h6rYSUb3ekokRY6f/YukArN979jcW+V/S8g0eT/N3VN3kTqWbQ428m9/8k0P/1aIhF36PccEl6EhOcAUCrXKZXXWS3XKd2vc/TRBG9O5ELC17MmWubD2nKhUKZa26Ba2+D3P+4/MNCFwg59oWVeYhkzgN/JDR8deKBoD7Y+ljEjGZ0sosXVTvbc6RHirr2reNy1OXd6pJsQ+gqjk8VWFYmHrwBzW/n+uMPFiRwHB2I7ih8ciHFxIkd/3Omk5tCDV1t+2nNu5sxxpDFNx+huNhVT3/zMDz8usXC3ddaHBj1GHj/As08fwTS7Kt1HBTmyN29vdwAw+/wbwLVOJ3uAD1wi/dUH7Qei66PfyuRj4Ik9is+hglfbkbfR3cnZm7chlUWLdwmprtCohX4HUtlOcQjLYCu+fzGJH2QRKvP3UNz8bWk1qMxjGTOMThZ3kvgLI5AzFfo379UAAAAASUVORK5CYII="
}',
CURLOPT_HTTPHEADER => array(
'Content-Type: application/json',
'Authorization: Bearer {seutokenaqui}' //Token cadastrado na conexão
),
));
$response = curl_exec($curl);
curl_close($curl);
echo $response;
