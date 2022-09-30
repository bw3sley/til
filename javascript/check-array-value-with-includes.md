---
title: "Verificar se um array contém um valor com includes"
author: "bw3sley"
slug: "check-array-value-with-includes"
tags:
  - javascript
  - arrays
created_at: "2022-09-29"

---

# Verificar se um array contém um valor com includes

`includes` retorna `true` quando o valor procurado está no array e `false` caso contrário.

```js
const roles = ["editor", "admin"];

roles.includes("admin"); // true
roles.includes("guest"); // false
```

Para objetos, a comparação considera a referência, não apenas suas propriedades.
