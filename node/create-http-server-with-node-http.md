---
title: "Criar um servidor HTTP com o módulo nativo do Node.js"
author: "bw3sley"
slug: "create-http-server-with-node-http"
tags:
  - node
  - http
created_at: "2023-06-02"

---

# Criar um servidor HTTP com o módulo nativo do Node.js

`createServer` recebe uma função chamada a cada requisição. Use `listen` para começar a aceitar conexões e `end` para encerrar a resposta.

```js
const http = require("node:http");

const server = http.createServer((request, response) => {
  response.end("Olá!");
});

server.listen(3333);
```
