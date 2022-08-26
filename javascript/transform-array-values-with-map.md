---
title: "Transformar valores de um array com map"
author: "bw3sley"
slug: "transform-array-values-with-map"
tags:
  - javascript
  - arrays
created_at: "2022-08-26"

---

# Transformar valores de um array com map

`map` cria um novo array com o resultado da função aplicada a cada elemento.

```js
const prices = [10, 20, 30];
const doubled = prices.map((price) => price * 2);

// doubled: [20, 40, 60]
// prices: [10, 20, 30]
```
