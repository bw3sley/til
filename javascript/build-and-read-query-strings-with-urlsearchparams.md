---
title: "Montar e ler query strings com `URLSearchParams`"
author: "bw3sley"
slug: "build-and-read-query-strings-with-urlsearchparams"
tags:
  - javascript
  - url
  - browser

created_at: "2023-02-06"

---

# Montar e ler query strings com `URLSearchParams`

`URLSearchParams` monta e lê query strings sem concatenar texto na mão. Ele já codifica espaços e caracteres especiais.

## Montar filtros de uma listagem de pedidos

```js
const params = new URLSearchParams({ status: "pago", page: "2" });
params.append("cliente", "Ana & Cia");

params.toString();
// "status=pago&page=2&cliente=Ana+%26+Cia"
```

O `&` do nome do cliente virou `%26`. Com concatenação, ele quebraria a URL.

## Ler uma query string existente

```js
const query = new URLSearchParams("?status=pago&page=2&tag=a&tag=b");

query.get("status");      // "pago"
query.get("inexistente"); // null
query.getAll("tag");      // ["a", "b"]
Number(query.get("page")); // 2
```

`get()` sempre devolve texto (ou `null`), então converta números com `Number()`.

## Alterar e remover parâmetros

```js
query.set("page", "3"); // troca o valor
query.delete("tag");    // remove todos com esse nome

query.toString();
// "status=pago&page=3"
```

## Usar junto com `URL`

```js
const url = new URL("https://loja.com/pedidos?status=pago");
url.searchParams.set("page", "2");

url.href;
// "https://loja.com/pedidos?status=pago&page=2"
```

`url.searchParams` já é um `URLSearchParams` ligado à URL: alterar um muda o outro.

Exemplos executados no Node.
