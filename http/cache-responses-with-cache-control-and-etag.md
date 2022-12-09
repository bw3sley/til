---
title: "Fazer cache de respostas com `Cache-Control` e `ETag`"
author: "bw3sley"
slug: "cache-responses-with-cache-control-and-etag"
tags:
  - http
  - cache
  - performance
created_at: "2022-12-09"

---

# Fazer cache de respostas com `Cache-Control` e `ETag`

`Cache-Control` diz por quanto tempo o cliente pode reutilizar uma resposta. O `ETag` é uma "impressão digital" do conteúdo, que permite perguntar ao servidor se algo mudou, sem baixar tudo de novo.

Primeira requisição:

```http
GET /products HTTP/1.1
Host: api.example.com
```

```http
HTTP/1.1 200 OK
Cache-Control: max-age=60
ETag: "v42"
Content-Type: application/json

[{ "id": 1, "name": "Tênis" }]
```

Durante 60 segundos, o navegador reutiliza a resposta **sem consultar o servidor**. Depois disso, ele pergunta se o conteúdo mudou, enviando o `ETag` recebido:

```http
GET /products HTTP/1.1
Host: api.example.com
If-None-Match: "v42"
```

Se nada mudou, o servidor responde sem corpo:

```http
HTTP/1.1 304 Not Modified
ETag: "v42"
```

O navegador mantém a cópia que já tem. Se mudou, o servidor devolve `200` com o novo conteúdo e um novo `ETag`.

Valores comuns de `Cache-Control`:

- **`max-age=60`:** pode reutilizar por 60 segundos.
- **`no-cache`:** pode guardar, mas deve validar com o servidor antes de usar.
- **`no-store`:** não guardar a resposta (dados sensíveis).
- **`public` / `private`:** se caches compartilhados (CDN) podem ou não guardar.

Um servidor Node.js com esses cabeçalhos:

```js
import http from "node:http";

const server = http.createServer((request, response) => {
  const etag = '"v42"';

  if (request.headers["if-none-match"] === etag) {
    response.writeHead(304, { ETag: etag });
    return response.end();
  }

  response.writeHead(200, {
    "Content-Type": "application/json",
    "Cache-Control": "max-age=60",
    ETag: etag,
  });
  response.end(JSON.stringify([{ id: 1, name: "Tênis" }]));
});

server.listen(3333);
```
