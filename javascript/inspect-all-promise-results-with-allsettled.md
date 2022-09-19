---
title: "Consultar todos os resultados de promises com Promise.allSettled"
author: "bw3sley"
slug: "inspect-all-promise-results-with-allsettled"
tags:
  - javascript
  - promises
created_at: "2022-09-19"

---

# Consultar todos os resultados de promises com Promise.allSettled

`Promise.allSettled` espera todas as promises terminarem e retorna os resultados na ordem de entrada, inclusive os das promises rejeitadas.

```js
Promise.allSettled([
  Promise.resolve("pronto"),
  Promise.reject("falhou"),
]).then((results) => console.log(results));

// [
//   { status: "fulfilled", value: "pronto" },
//   { status: "rejected", reason: "falhou" }
// ]
```
