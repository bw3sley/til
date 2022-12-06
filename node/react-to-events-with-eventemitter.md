---
title: "Reagir a eventos com EventEmitter"
author: "bw3sley"
slug: "react-to-events-with-eventemitter"
tags:
  - node
  - events
created_at: "2022-12-06"

---

# Reagir a eventos com EventEmitter

`EventEmitter`, do módulo `node:events`, permite que uma parte do código emita um evento e outras partes reajam a ele sem se conhecerem.

```js
import { EventEmitter } from "node:events";

const emitter = new EventEmitter();

emitter.on("order:created", (order) => console.log("Enviar e-mail", order.id));
emitter.on("order:created", (order) => console.log("Reservar estoque", order.id));
emitter.once("order:created", (order) => console.log("Primeiro pedido", order.id));

emitter.emit("order:created", { id: 1 });
// Enviar e-mail 1
// Reservar estoque 1
// Primeiro pedido 1

emitter.emit("order:created", { id: 2 });
// Enviar e-mail 2
// Reservar estoque 2
```

- `on` registra um listener que roda a cada emissão.
- `once` roda uma única vez e depois é removido.
- `emit` retorna `true` se havia algum listener e `false` caso contrário.
