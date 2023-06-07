---
title: "Registrar um grupo de rotas com prefixo no Fastify"
author: "bw3sley"
slug: "register-fastify-routes-with-a-prefix"
tags:
  - node
  - fastify
created_at: "2023-06-06"

---

# Registrar um grupo de rotas com prefixo no Fastify

Ao registrar uma função de rotas, a opção `prefix` adiciona o mesmo prefixo aos caminhos definidos nela.

```js
const app = require("fastify")();

async function userRoutes(server) {
  server.get("/", async () => ({ users: [] }));
}

app.register(userRoutes, { prefix: "/users" });
app.listen({ port: 3333 });
// GET /users/ retorna { "users": [] }
```
