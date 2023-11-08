---
title: "Executar um handler uma vez com one() e disparar eventos com trigger()"
author: "bw3sley"
slug: "run-a-handler-once-and-fire-events-with-one-and-trigger"
tags:
  - jquery
  - events
created_at: "2023-11-08"

---

# Executar um handler uma vez com one() e disparar eventos com trigger()

`.one()` registra um handler que roda apenas na primeira vez e depois é removido. `.trigger()` dispara um evento por código.

```js
let count = 0;

$("#btn").one("click", () => count++);

$("#btn").trigger("click").trigger("click");

count; // 1
```

`trigger` também aceita eventos personalizados e dados extras:

```js
$("#orders").on("order:paid", function (event, orderId) {
  console.log(`Pedido ${orderId} pago`);
});

$("#orders").trigger("order:paid", [42]);
// Pedido 42 pago
```

Os dados extras vão em array e chegam como argumentos após o `event`. Quando o evento é disparado, o jQuery também percorre a árvore para cima (bubbling), como em um evento real.
