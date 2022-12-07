---
title: "Escolher um elemento pela posição com eq(), first() e last()"
author: "bw3sley"
slug: "pick-an-element-by-position-with-eq-first-and-last"
tags:
  - jquery
  - selection
created_at: "2022-12-07"

---

# Escolher um elemento pela posição com eq(), first() e last()

`.eq(índice)` reduz o conjunto a um único elemento pela posição, começando em zero. Índices negativos contam a partir do fim.

```html
<ul id="orders">
  <li class="order paid" data-id="1">Pedido 1</li>
  <li class="order pending" data-id="2">Pedido 2</li>
  <li class="order paid" data-id="3">Pedido 3</li>
  <li class="order canceled" data-id="4"><span class="tag">x</span>Pedido 4</li>
</ul>
```

```js
$("li").eq(1).text();    // "Pedido 2"
$("li").eq(-1).text();   // "Pedido 4"
```

`.eq()` retorna um objeto jQuery, então dá para continuar encadeando:

```js
$("li").eq(0).addClass("highlight");
```

Para o primeiro e o último existem atalhos: `.first()` e `.last()`.

```js
$("li").first().text();  // "Pedido 1"
$("li").last().text();   // "Pedido 4"
```

Não confunda com `.get(índice)`, que devolve o elemento DOM puro, e não um objeto jQuery. Já o seletor `:eq()` está obsoleto, então prefira sempre o método.
