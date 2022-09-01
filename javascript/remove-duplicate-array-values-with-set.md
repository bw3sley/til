---
title: "Remover valores duplicados de um array com Set"
author: "bw3sley"
slug: "remove-duplicate-array-values-with-set"
tags:
  - javascript
  - arrays
created_at: "2022-09-01"

---

# Remover valores duplicados de um array com Set

Um `Set` armazena valores únicos. Com spread, seus valores podem ser colocados novamente em um array.

```js
const numbers = [1, 2, 2, 3, 1];
const unique = [...new Set(numbers)];

// unique: [1, 2, 3]
```

Objetos são comparados por referência, não pelo conteúdo de suas propriedades.
