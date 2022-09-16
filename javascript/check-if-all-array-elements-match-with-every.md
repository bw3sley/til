---
title: "Verificar se todos os elementos atendem à condição com every"
author: "bw3sley"
slug: "check-if-all-array-elements-match-with-every"
tags:
  - javascript
  - arrays
created_at: "2022-09-16"

---

# Verificar se todos os elementos atendem à condição com every

`every` retorna `true` quando todos os elementos satisfazem a condição. Para um array vazio, também retorna `true`.

```js
const ages = [18, 21, 30];
const allAdults = ages.every((age) => age >= 18);

// allAdults: true
```
