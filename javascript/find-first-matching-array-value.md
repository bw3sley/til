---
title: "Encontrar o primeiro elemento correspondente com find"
author: "bw3sley"
slug: "find-first-matching-array-value"
tags:
  - javascript
  - arrays
created_at: "2022-09-14"

---

# Encontrar o primeiro elemento correspondente com find

`find` retorna o primeiro elemento que satisfaz a condição, ou `undefined` se nenhum corresponder.

```js
const numbers = [3, 8, 10];
const firstEven = numbers.find((number) => number % 2 === 0);

// firstEven: 8
```
