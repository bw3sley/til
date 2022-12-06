---
title: "Encontrar o último item que atende a uma condição com findLast"
author: "bw3sley"
slug: "find-last-match-with-array-findlast"
tags:
  - javascript
  - array
created_at: "2022-12-05"

---

# Encontrar o último item que atende a uma condição com findLast

`findLast` percorre o array do fim para o começo e retorna o último elemento que satisfaz a condição. `findLastIndex` faz o mesmo, mas retorna a posição.

```js
const orders = [
  { id: 1, status: "paid", total: 50 },
  { id: 2, status: "pending", total: 30 },
  { id: 3, status: "paid", total: 80 },
  { id: 4, status: "canceled", total: 20 },
];

orders.findLast((order) => order.status === "paid");
// { id: 3, status: 'paid', total: 80 }

orders.findLastIndex((order) => order.status === "paid");
// 2

orders.findLast((order) => order.status === "refunded");
// undefined
```

Sem encontrar nenhum item, `findLast` retorna `undefined` e `findLastIndex` retorna `-1`.
