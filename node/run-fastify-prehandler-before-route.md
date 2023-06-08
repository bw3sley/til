---
title: "Executar uma verificação antes da rota com preHandler"
author: "bw3sley"
slug: "run-fastify-prehandler-before-route"
tags:
  - node
  - fastify
created_at: "2023-06-07"

---

# Executar uma verificação antes da rota com preHandler

O `preHandler` é executado antes do manipulador da rota. Ele pode encerrar a resposta quando uma condição não for atendida.

```js
const app = require("fastify")();

app.get("/report", {
  preHandler: async (request, reply) => {
    if (!request.headers["x-client-id"]) {
      return reply.code(400).send({ error: "Identificador ausente" });
    }
  },
}, async () => ({ report: "disponível" }));

app.listen({ port: 3333 });
```
