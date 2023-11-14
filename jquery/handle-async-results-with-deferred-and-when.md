---
title: "Tratar resultados assíncronos com $.Deferred e $.when()"
author: "bw3sley"
slug: "handle-async-results-with-deferred-and-when"
tags:
  - jquery
  - promises
created_at: "2023-11-14"

---

# Tratar resultados assíncronos com $.Deferred e $.when()

`$.Deferred()` cria um objeto que representa uma operação que ainda vai terminar. Quem a executa chama `resolve` ou `reject`, e quem espera registra `done`, `fail` e `always`.

```js
const payment = $.Deferred();

payment
  .done((value) => console.log("done", value))
  .always(() => console.log("always"));

payment.resolve(42);
// done 42
// always
```

`$.when()` aguarda várias operações juntas:

```js
$.when($.Deferred().resolve("pedido"), $.Deferred().resolve("cliente"))
  .done((order, customer) => console.log("when", order, customer));
// when pedido cliente
```

`done` roda quando todas são resolvidas. Basta uma ser rejeitada para `fail` rodar. Em código novo, `Promise` e `async/await` cobrem esses casos, mas o `Deferred` ainda é comum em projetos com jQuery.
