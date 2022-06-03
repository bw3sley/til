---
title: "Converter callbacks em promises com util.promisify"
author: "bw3sley"
slug: "convert-callbacks-to-promises-with-util-promisify"
tags:
  - node
  - promises
created_at: "2022-06-03"

---

# Converter callbacks em promises com util.promisify

`util.promisify` transforma uma função no estilo callback do Node, que recebe `(erro, resultado)`, em uma função que retorna promise.

```js
import { promisify } from "node:util";
import { stat } from "node:fs";

const statAsync = promisify(stat);

const info = await statAsync(".");
info.isDirectory(); // true
```

Também funciona com funções suas, desde que o último argumento seja um callback `(erro, valor)`:

```js
function findOrder(id, callback) {
  setTimeout(() => callback(null, { id }), 10);
}

const findOrderAsync = promisify(findOrder);

await findOrderAsync(1); // { id: 1 }
```

Muitos módulos já têm versões com promises prontas, como `node:fs/promises`, que são preferíveis. Use `promisify` para funções antigas sem essa versão.
