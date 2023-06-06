---
title: "Enviar uma resposta JSON com o servidor HTTP do Node.js"
author: "bw3sley"
slug: "send-json-response-with-node-http"
tags:
  - node
  - http
created_at: "2023-06-05"

---

# Enviar uma resposta JSON com o servidor HTTP do Node.js

Defina `Content-Type` como `application/json` e serialize o objeto antes de encerrar a resposta.

```js
const http = require("node:http");

http.createServer((request, response) => {
  response.writeHead(200, { "Content-Type": "application/json" });
  response.end(JSON.stringify({ message: "Olá!" }));
}).listen(3333);
```
