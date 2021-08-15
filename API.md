# Documentação da API do Grãos

Recebe uma imagem de metalografia, realiza o processamento e retorna o número de grãos.

## Solicitação

<b> Método e URI: </b> POST https://n0jbrn04n2.execute-api.sa-east-1.amazonaws.com/V01/grain-api

<b> Cabeçalhos: </b> Nenhum

<b> Parâmetros de URI: </b> Nenhum

<b> Corpo da Solicitação: </b>

inputImage - cadeia de caracteres. Imagem a ser analisada, codificada em base64.

## Resposta
<b> Códigos: </b>

200 OK - Processamento realizado com sucesso

<b> Corpo da resposta: </b>

id - número inteiro. Número identificador da imagem.

outputImage - cadeia de caracteres. Imagem em base64 do resultado do processamento.

message - cadeia de caracteres. Mensagem com informações sobre o processamento.

count - número inteiro. Número de grãos identificado na imagem.

time - número com ponto flutuante. Tempo em segundos demandado pelo processamento da imagem.

scale - número inteiro. Não suportado na versão atual da API.

## Exemplo

Analisando uma imagem

<b> Solicitação em Javascript: </b>

Neste exemplo, a imagem já foi préviamente codificada em base64.
```
var xhr = new XMLHttpRequest();
xhr.open("POST", "https://n0jbrn04n2.execute-api.sa-east-1.amazonaws.com/V01/grain-api");

xhr.setRequestHeader("Content-Type", "application/json");

xhr.onreadystatechange = function () {
   if (xhr.readyState === 4) {
      console.log(xhr.status);
      console.log(xhr.responseText);
   }};

var data = '{"inputImage": "data:image/jpeg;base64,/9j ... rU/9k="}';

xhr.send(data);
```

<b> Solicitação Bruta: </b>

Conteúdo das cadeias de caracteres foi reduzido para facilitar a leitura.
```
POST /V01/grain-api HTTP/1.1
Host: n0jbrn04n2.execute-api.sa-east-1.amazonaws.com
Content-Type: application/json
Content-Length: 6505

{
    "inputImage": "data:image/jpeg;base64,/9j ... rU/9k="
}
```

<b> Resposta: </b>

Conteúdos foram editados para facilitar a leitura.
```
HTTP/1.1 200 OK
Date: Fri, 13 Aug 2021 22:16:36 GMT
Content-Type: application/json
Content-Length: 6953
Connection: keep-alive

{
    "statusCode": 200,
    "headers": { ...
    },
    "body": 
        "{\"id\": 0, 
        \"scale\": 0, 
        \"outputImage\": \"b'/9j ... Y/9k='\", 
        \"message\": \"success: read inputImage in event\\nsuccess: user image read\\nsuccess: image processed\\n\", 
        \"count\": 7, 
        \"time\": 0.12}"
}
```