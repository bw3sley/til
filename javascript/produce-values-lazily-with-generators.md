---
title: "Produzir valores sob demanda com generators"
author: "bw3sley"
slug: "produce-values-lazily-with-generators"
tags:
  - javascript
  - iterators
created_at: "2022-05-12"

---

# Produzir valores sob demanda com generators

Uma função `function*` pausa a cada `yield` e continua de onde parou na próxima chamada de `next()`.

```js
function* ids() {
  let n = 1;
  while (true) yield n++;
}

const generator = ids();
generator.next().value; // 1
generator.next().value; // 2
```

Mesmo com um loop infinito, só é calculado o que for pedido. Outro uso comum é paginar uma lista:

```js
function* pages(items, size) {
  for (let i = 0; i < items.length; i += size) {
    yield items.slice(i, i + size);
  }
}

[...pages([1, 2, 3, 4, 5], 2)];
// [[1, 2], [3, 4], [5]]
```

Generators também funcionam em `for...of` e com spread, pois são iteráveis. Com `return()` ou `break`, o generator é encerrado.
