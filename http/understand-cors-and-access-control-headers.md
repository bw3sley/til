---
title: "Entender o CORS e os cabeçalhos `Access-Control-*`"
author: "bw3sley"
slug: "understand-cors-and-access-control-headers"
tags:
  - http
  - cors
  - seguranca
created_at: "2022-12-08"

---

# Entender o CORS e os cabeçalhos `Access-Control-*`

O navegador bloqueia, por padrão, que uma página de uma origem leia respostas de **outra origem** (domínio, porta ou protocolo diferentes). O CORS é o mecanismo pelo qual o servidor autoriza isso com cabeçalhos.

Cenário: a página em `https://app.example.com` chama a API em `https://api.example.com`.

```js
const response = await fetch("https://api.example.com/orders", {
  headers: { "Content-Type": "application/json" },
});
```

A API precisa responder com os cabeçalhos:

```http
HTTP/1.1 200 OK
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, DELETE
Access-Control-Allow-Headers: Content-Type, Authorization
```

Para requisições "não simples" (por exemplo, `PUT`, `DELETE` ou com `Authorization`), o navegador envia antes uma pergunta, chamada **preflight**:

```http
OPTIONS /orders HTTP/1.1
Origin: https://app.example.com
Access-Control-Request-Method: DELETE
Access-Control-Request-Headers: authorization
```

Se o servidor responder permitindo, o navegador envia a requisição real.

Exemplo de configuração em um servidor Node.js:

```js
import http from "node:http";

const server = http.createServer((request, response) => {
  response.setHeader("Access-Control-Allow-Origin", "https://app.example.com");
  response.setHeader("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE");
  response.setHeader("Access-Control-Allow-Headers", "Content-Type, Authorization");

  if (request.method === "OPTIONS") {
    response.writeHead(204); // responde ao preflight
    return response.end();
  }

  response.writeHead(200, { "Content-Type": "application/json" });
  response.end(JSON.stringify({ orders: [] }));
});

server.listen(3333);
```

O CORS é uma regra do **navegador**: ferramentas como `curl` e outros servidores não são bloqueados. Evite `Access-Control-Allow-Origin: *` em APIs que usam cookies ou dados privados.
