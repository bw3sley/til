---
title: "Percorrer e transformar com each() e map()"
author: "bw3sley"
slug: "iterate-and-transform-with-each-and-map"
tags:
  - jquery
  - iteration
created_at: "2023-11-01"

---

# Percorrer e transformar com each() e map()

`.each()` executa uma função para cada elemento. `.map()` transforma cada elemento em um valor e devolve um novo conjunto, que vira array com `.get()`.

```html
<ul id="orders">
  <li class="order paid" data-id="1">Pedido 1</li>
  <li class="order pending" data-id="2">Pedido 2</li>
  <li class="order paid" data-id="3">Pedido 3</li>
  <li class="order canceled" data-id="4"><span class="tag">x</span>Pedido 4</li>
</ul>
```

```js
$("li").each(function (index) {
  console.log(`${index}: ${$(this).data("id")}`);
});
// 0: 1
// 1: 2
// 2: 3
// 3: 4

$("li").map((index, element) => $(element).data("id")).get();
// [1, 2, 3, 4]
```

Dentro do `each`, `this` é o elemento DOM. Retornar `false` interrompe o loop:

```js
$("li").each(function () {
  if ($(this).is(".canceled")) return false; // equivalente a break
});
```

Em `map`, retornar `null` ou `undefined` descarta o item do resultado.
