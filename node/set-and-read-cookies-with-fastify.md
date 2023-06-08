---
title: "Definir e ler cookies com Fastify"
author: "bw3sley"
slug: "set-and-read-cookies-with-fastify"
tags:
  - node
  - fastify
  - cookies
created_at: "2023-06-08"

---

# Definir e ler cookies com Fastify

O plugin `@fastify/cookie` disponibiliza `reply.setCookie` e `request.cookies`. O cliente precisa devolver o cookie em uma requisição posterior para que ele apareça na leitura.

```js
const app = require("fastify")();
app.register(require("@fastify/cookie"));

app.get("/set", async (request, reply) => {
  return reply.setCookie("theme", "dark", { path: "/" }).send({ ok: true });
});

app.get("/theme", async (request) => ({ theme: request.cookies.theme }));
app.listen({ port: 3333 });
```

Esse exemplo armazena uma preferência, não uma credencial de autenticação.
