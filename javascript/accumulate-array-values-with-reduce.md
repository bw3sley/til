---
title: "Acumular valores de um array com reduce"
author: "bw3sley"
slug: "accumulate-array-values-with-reduce"
tags:
  - javascript
  - arrays
created_at: "2022-08-30"

---

# Acumular valores de um array com reduce

`reduce` passa um acumulador e cada elemento para uma função. O segundo argumento define o valor inicial do acumulador.

```js
const prices = [10, 20, 30];
const total = prices.reduce((sum, price) => sum + price, 0);

// total: 60
```
