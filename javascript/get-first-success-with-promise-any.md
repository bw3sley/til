---
title: "Pegar a primeira promise bem-sucedida com Promise.any"
author: "bw3sley"
slug: "get-first-success-with-promise-any"
tags:
  - javascript
  - promises
created_at: "2022-12-22"

---

# Pegar a primeira promise bem-sucedida com Promise.any

`Promise.any` resolve com o valor da primeira promise que for cumprida, ignorando as que falharem. Diferente de `Promise.race`, uma rejeição rápida não encerra a disputa.

```js
const wait = (ms, value, fail = false) =>
  new Promise((resolve, reject) =>
    setTimeout(() => (fail ? reject(new Error(value)) : resolve(value)), ms)
  );

const result = await Promise.any([
  wait(50, "servidor A", true),
  wait(100, "servidor B"),
  wait(200, "servidor C"),
]);

console.log(result); // servidor B
```

Se todas falharem, a promise é rejeitada com um `AggregateError`, que guarda cada erro em `errors`.

```js
try {
  await Promise.any([wait(10, "x", true), wait(20, "y", true)]);
} catch (error) {
  console.log(error.constructor.name); // AggregateError
  console.log(error.errors.map((e) => e.message)); // [ 'x', 'y' ]
}
```
