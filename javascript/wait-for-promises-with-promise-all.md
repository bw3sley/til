---
title: "Aguardar várias promises com Promise.all"
author: "bw3sley"
slug: "wait-for-promises-with-promise-all"
tags:
  - javascript
  - promises
created_at: "2022-09-02"

---

# Aguardar várias promises com Promise.all

`Promise.all` retorna uma promise que é resolvida quando todas as promises recebidas são resolvidas. Os resultados mantêm a ordem da entrada; se uma rejeitar, a promise retornada também é rejeitada.

```js
const first = Promise.resolve("Ana");
const second = Promise.resolve("Bia");

Promise.all([first, second]).then((names) => {
  console.log(names); // ["Ana", "Bia"]
});
```
