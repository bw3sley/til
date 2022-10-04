---
title: "Criar um objeto a partir de pares com Object.fromEntries"
author: "bw3sley"
slug: "create-object-from-entries"
tags:
  - javascript
  - objects
created_at: "2022-10-04"

---

# Criar um objeto a partir de pares com Object.fromEntries

`Object.fromEntries` transforma pares de chave e valor em propriedades de um novo objeto.

```js
const entries = [["name", "Ana"], ["age", 30]];
const user = Object.fromEntries(entries);

// user: { name: "Ana", age: 30 }
```
