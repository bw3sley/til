---
title: "Registrar logs em uma rota do Fastify com `pino`"
author: "bw3sley"
slug: "log-requests-with-pino-in-a-fastify-route"
tags:
  - node
  - fastify
  - pino
  - logs
created_at: "2024-11-14"

---

# Registrar logs em uma rota do Fastify com `pino`

O Fastify já vem com o `pino` embutido. Basta ligar o `logger` e cada requisição passa a ter logs estruturados em JSON.

## Ligando

```js
import Fastify from "fastify";

const app = Fastify({ logger: true });

app.post("/pedidos", async (request, reply) => {
  const { id } = request.body;

  request.log.info({ pedidoId: id }, "pedido recebido");

  if (!id) {
    request.log.warn("pedido sem id");
    return reply.code(400).send({ erro: "id obrigatório" });
  }

  return { ok: true };
});
```

Cada requisição gera, sozinha, duas linhas `"incoming request"` e `"request completed"`. Todas as linhas da mesma requisição, inclusive as do `request.log`, levam um `reqId` (por exemplo `req-1`), o que permite filtrar tudo de um pedido só.

## Campos extras

O primeiro argumento é um objeto com os dados; o segundo, a mensagem:

```js
request.log.info({ pedidoId: 42, total: 120.5 }, "pedido criado");
```

## Níveis

```js
const app = Fastify({ logger: { level: "warn" } });
```

Com `warn`, os logs `info` não aparecem. Do mais verboso ao mais grave: `trace`, `debug`, `info`, `warn`, `error`, `fatal`.

## Escondendo dados sensíveis com `redact`

```js
const app = Fastify({
  logger: {
    redact: {
      paths: ["cliente.cpf", "req.headers.authorization"],
      censor: "[oculto]",
    },
  },
});

request.log.info({ cliente: { cpf: "123.456.789-00" } }, "cliente validado");
// "cliente":{"cpf":"[oculto]"}
```

Por padrão o cabeçalho `Authorization` **não** é gravado, mas qualquer campo que você mesmo colocar no objeto aparece. Liste o que precisa ser escondido.

## Reaproveitando o id da requisição

```js
const app = Fastify({ logger: true, requestIdHeader: "x-request-id" });
```

Se o cliente enviar `x-request-id: req-abc`, o `reqId` do log será `req-abc`.

## Erros

```js
request.log.error({ err }, "falha ao salvar o pedido");
```

O `pino` serializa o erro em `type`, `message` e `stack`.

## Leitura bonita no desenvolvimento

```bash
npm i -D pino-pretty
```

```js
const app = Fastify({
  logger: {
    transport: {
      target: "pino-pretty",
      options: { translateTime: "HH:MM:ss", ignore: "pid,hostname" },
    },
  },
});
```

Use o `pino-pretty` só em desenvolvimento. Em produção, mantenha o JSON puro, que é o que as ferramentas de log esperam.

## Teste

Executado com Fastify 5.12 e pino 10.4, usando `app.inject`: as linhas automáticas com `reqId`, `request.log` com campos extras, o `redact` (o CPF virou `[oculto]`), o `level: "warn"` escondendo os `info`, o `requestIdHeader`, a serialização do erro e o `pino-pretty`.
