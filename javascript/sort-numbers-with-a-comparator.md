---
title: "Ordenar números com uma função comparadora"
author: "bw3sley"
slug: "sort-numbers-with-a-comparator"
tags:
  - javascript
  - arrays
created_at: "2022-09-30"

---

# Ordenar números com uma função comparadora

Sem comparador, `sort` compara os elementos como strings. Para ordenar números de forma crescente, use uma função que retorne a diferença entre eles.

```js
const numbers = [10, 2, 1];
numbers.sort((a, b) => a - b);

// numbers: [1, 2, 10]
```

`sort` altera o array original. Para preservá-lo, ordene uma cópia: `[...numbers].sort((a, b) => a - b)`.
