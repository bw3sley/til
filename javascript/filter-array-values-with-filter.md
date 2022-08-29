---
title: "Selecionar valores de um array com filter"
author: "bw3sley"
slug: "filter-array-values-with-filter"
tags:
  - javascript
  - arrays
created_at: "2022-08-29"

---

# Selecionar valores de um array com filter

`filter` cria um novo array com os elementos para os quais a função retorna um valor verdadeiro.

```js
const numbers = [1, 2, 3, 4];
const even = numbers.filter((number) => number % 2 === 0);

// even: [2, 4]
```
