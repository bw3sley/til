---
title: "Cancelar uma requisição fetch com AbortController"
author: "bw3sley"
slug: "cancel-fetch-with-abortcontroller"
tags:
  - javascript
  - fetch
created_at: "2022-12-23"

---

# Cancelar uma requisição fetch com AbortController

`AbortController` cria um sinal que pode ser passado ao `fetch`. Ao chamar `abort()`, a requisição é cancelada e a promise é rejeitada com `AbortError`.

```js
const controller = new AbortController();

setTimeout(() => controller.abort(), 3000);

try {
  const response = await fetch("https://api.example.com/orders", {
    signal: controller.signal,
  });
  const orders = await response.json();
} catch (error) {
  if (error.name === "AbortError") {
    console.log("Requisição cancelada");
  } else {
    throw error;
  }
}
```

Para cancelar apenas por tempo limite, `AbortSignal.timeout` dispensa o controller. Nesse caso o erro tem o nome `TimeoutError`.

```js
try {
  await fetch("https://api.example.com/orders", {
    signal: AbortSignal.timeout(3000),
  });
} catch (error) {
  console.log(error.name); // TimeoutError
}
```

Em React, o mesmo padrão cancela requisições pendentes quando o componente é desmontado, chamando `controller.abort()` na função de limpeza do `useEffect`.
