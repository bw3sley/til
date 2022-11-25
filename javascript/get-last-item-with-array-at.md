---
title: "Acessar o último item com `Array.prototype.at()`"
author: "bw3sley"
slug: "get-last-item-with-array-at"
tags:
  - javascript
  - arrays
created_at: "2022-11-25"

---

# Acessar o último item com `Array.prototype.at()`

O método `at()` aceita **índices negativos**, que contam a partir do fim: `-1` é o último item, `-2` o penúltimo. Evita a conta `array[array.length - 1]`.

```js
const orders = [10, 20, 30];

// jeito antigo
console.log(orders[orders.length - 1]); // 30

// com at()
console.log(orders.at(-1)); // 30
console.log(orders.at(-2)); // 20
console.log(orders.at(0)); // 10

// lista vazia não gera erro
console.log([].at(-1)); // undefined

// também funciona em strings
console.log("hello".at(-1)); // "o"
```

A vantagem aparece quando o array vem de uma chamada:

```js
function getLatestOrders() {
  return [101, 102, 103];
}

// sem at() seria preciso guardar o resultado em uma variável
console.log(getLatestOrders().at(-1)); // 103
```

Com colchetes, `orders[-1]` não funciona como índice negativo: devolve `undefined`.
