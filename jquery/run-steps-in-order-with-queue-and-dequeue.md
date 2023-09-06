---
title: "Executar etapas em sequência com queue() e dequeue()"
author: "bw3sley"
slug: "run-steps-in-order-with-queue-and-dequeue"
tags:
  - jquery
  - queue
created_at: "2023-09-06"

---

# Executar etapas em sequência com queue() e dequeue()

Cada elemento tem filas de funções. `.queue()` adiciona uma função ao fim da fila e a função só avança para a próxima quando chama `next()`.

```js
const card = $("#card");

card.queue("steps", function (next) {
  console.log("Validar pedido");
  next();
});

card.queue("steps", function (next) {
  console.log("Cobrar cliente");
  next();
});

card.queue("steps").length; // 2

card.dequeue("steps");
// Validar pedido
// Cobrar cliente

card.queue("steps").length; // 0
```

Pontos importantes:

- Se o nome da fila for omitido, ela é a `fx`, que o jQuery usa para animações e que inicia sozinha.
- Filas com outro nome, como `"steps"`, precisam de `.dequeue("steps")` para começar.
- Esquecer de chamar `next()` trava a fila nessa etapa.
