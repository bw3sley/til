---
title: "Validar o corpo de uma requisição Fastify com Zod"
author: "bw3sley"
slug: "validate-fastify-request-body-with-zod"
tags:
  - node
  - fastify
  - zod
created_at: "2023-06-07"

---

# Validar o corpo de uma requisição Fastify com Zod

`safeParse` permite verificar o corpo antes de usá-lo e responder com erro quando os dados não correspondem ao esquema.

```js
const app = require("fastify")();
const { z } = require("zod");
const bodySchema = z.object({ name: z.string().min(1) });

app.post("/users", async (request, reply) => {
  const result = bodySchema.safeParse(request.body);
  if (!result.success) {
    return reply.code(400).send({ error: "Nome inválido" });
  }
  return reply.code(201).send({ name: result.data.name });
});

app.listen({ port: 3333 });
```
