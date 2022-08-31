---
title: "Acessar propriedades opcionais com optional chaining"
author: "bw3sley"
slug: "access-optional-properties-with-optional-chaining"
tags:
  - javascript
  - operators
created_at: "2022-08-31"

---

# Acessar propriedades opcionais com optional chaining

O operador `?.` retorna `undefined` quando o valor à sua esquerda é `null` ou `undefined`, sem tentar acessar a propriedade seguinte.

```js
const user = { name: "Ana" };
const city = user.address?.city;

// city: undefined
```
