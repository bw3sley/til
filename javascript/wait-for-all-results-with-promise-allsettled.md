---
title: "Esperar todos os resultados com Promise.allSettled"
author: "bw3sley"
slug: "wait-for-all-results-with-promise-allsettled"
tags:
  - javascript
  - promises
created_at: "2022-05-27"

---

# Esperar todos os resultados com Promise.allSettled

`Promise.allSettled` aguarda todas as promises terminarem, cumpridas ou rejeitadas, e retorna o resultado de cada uma. Diferente de `Promise.all`, uma falha não interrompe as demais.

```js
const results = await Promise.allSettled([
  Promise.resolve(1),
  Promise.reject(new Error("falhou")),
]);

// [
//   { status: "fulfilled", value: 1 },
//   { status: "rejected", reason: Error: falhou }
// ]
```

Para separar sucessos e falhas:

```js
const ok = results.filter((r) => r.status === "fulfilled").map((r) => r.value);
const failed = results.filter((r) => r.status === "rejected").map((r) => r.reason.message);

ok;      // [1]
failed;  // ["falhou"]
```

Serve para enviar vários e-mails ou chamadas independentes e relatar quais falharam, sem perder o resto.
