---
title: "Tratar erros de funções síncronas e assíncronas com `Promise.try`"
author: "bw3sley"
slug: "wrap-sync-and-async-code-with-promise-try"
tags:
  - javascript
  - promise
  - async
created_at: "2024-11-01"

---

# Tratar erros de funções síncronas e assíncronas com `Promise.try`

`Promise.try(fn, ...args)` executa `fn` e devolve sempre uma `Promise`: se `fn` retornar um valor, ele vira uma promessa resolvida; se `fn` lançar um erro **síncrono**, ele vira uma promessa rejeitada.

## O problema

Uma função que às vezes é síncrona e às vezes assíncrona deixa o erro escapar do `.catch`:

```js
function lerPedido(id) {
  if (!Number.isInteger(id)) throw new Error("id inválido"); // erro síncrono
  return fetchPedido(id); // devolve uma Promise
}

// o throw acontece ANTES de existir uma Promise
lerPedido("abc").catch(console.error); // não captura: o erro sobe como exceção
```

## A solução

```js
Promise.try(lerPedido, "abc")
  .then((pedido) => console.log(pedido))
  .catch((erro) => console.error(erro.message)); // "id inválido"
```

Os argumentos extras são repassados para a função: `Promise.try(lerPedido, 5)` chama `lerPedido(5)`.

## Antes do `Promise.try`

O jeito antigo de obter o mesmo efeito:

```js
new Promise((resolve) => resolve(lerPedido("abc"))).catch(console.error);
// ou
Promise.resolve().then(() => lerPedido("abc")); // mas adia a execução para o próximo ciclo
```

A segunda forma **atrasa** a chamada. O `Promise.try` chama `fn` na hora, de forma síncrona.

## Cuidados

- Um valor comum também vira promessa: `Promise.try(() => 42)` resolve com `42`.
- Funções `async` que lançam erro já viram rejeição, então o ganho é para funções que **não** são `async`.
- O nome é `try`, mas não troca o `try/catch` quando você usa `await`.

## Suporte

Segundo o `@mdn/browser-compat-data`: Chrome 128, Firefox 134, Safari 18.2 e Node.js 23.

Executado no Node.js 26: o valor retornado vira promessa, o `throw` síncrono cai no `.catch`, os argumentos são repassados e o exemplo sem `Promise.try` deixa o erro escapar. A função `fetchPedido` é fictícia e não foi executada.
