---
title: "Criar uma fila própria para processar tarefas com queue()"
author: "bw3sley"
slug: "create-a-custom-queue-to-process-orders"
tags:
  - jquery
  - queue
created_at: "2023-09-12"

---

# Criar uma fila própria para processar tarefas com queue()

Filas com nome próprio servem para sequenciar tarefas assíncronas que não são animações. Cada tarefa chama `next()` quando termina, mesmo que isso seja depois de uma espera.

```js
const processor = $({});   // um objeto vazio serve como dono da fila

function enqueueOrder(id) {
  processor.queue("orders", function (next) {
    console.log(`Processando pedido ${id}`);
    setTimeout(() => {
      console.log(`Pedido ${id} concluído`);
      next();
    }, 500);
  });
}

enqueueOrder(1);
enqueueOrder(2);

processor.dequeue("orders");
// Processando pedido 1
// Pedido 1 concluído
// Processando pedido 2
// Pedido 2 concluído
```

Os pedidos rodam um de cada vez, na ordem em que entraram, sem precisar de uma biblioteca de filas. O `$({})` permite usar a fila fora de qualquer elemento da página.

Para a fila avançar sozinha ao adicionar a primeira tarefa, basta chamar `dequeue` apenas se ela estava vazia.
