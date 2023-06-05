---
title: "Diferenciar requisições HTTP por método e caminho"
author: "bw3sley"
slug: "route-http-requests-by-method-and-path"
tags:
  - node
  - http
created_at: "2023-06-05"

---

# Diferenciar requisições HTTP por método e caminho

No servidor HTTP nativo, `request.method` e `request.url` permitem decidir qual resposta enviar.

```js
const http = require("node:http");

http.createServer((request, response) => {
  const path = new URL(request.url, "http://localhost").pathname;
  if (request.method === "GET" && path === "/users") {
    return response.end("Lista de usuários");
  }

  response.statusCode = 404;
  response.end("Rota não encontrada");
}).listen(3333);
```
