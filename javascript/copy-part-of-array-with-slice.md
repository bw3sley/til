---
title: "Copiar parte de um array com slice"
author: "bw3sley"
slug: "copy-part-of-array-with-slice"
tags:
  - javascript
  - arrays
created_at: "2022-09-29"

---

# Copiar parte de um array com slice

`slice` retorna um novo array a partir do índice inicial até antes do índice final, sem alterar o original.

```js
const letters = ["a", "b", "c", "d"];
const middle = letters.slice(1, 3);

// middle: ["b", "c"]
// letters: ["a", "b", "c", "d"]
```

A cópia é superficial: objetos contidos nos dois arrays continuam sendo as mesmas referências.
