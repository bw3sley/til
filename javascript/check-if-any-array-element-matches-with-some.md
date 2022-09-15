---
title: "Verificar se algum elemento atende à condição com some"
author: "bw3sley"
slug: "check-if-any-array-element-matches-with-some"
tags:
  - javascript
  - arrays
created_at: "2022-09-15"

---

# Verificar se algum elemento atende à condição com some

`some` retorna `true` quando pelo menos um elemento satisfaz a condição. Para um array vazio, retorna `false`.

```js
const ages = [15, 18, 21];
const hasAdult = ages.some((age) => age >= 18);

// hasAdult: true
```
