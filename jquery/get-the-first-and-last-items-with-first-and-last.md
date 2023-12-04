---
title: "Pegar o primeiro e o último item com first() e last()"
author: "bw3sley"
slug: "get-the-first-and-last-items-with-first-and-last"
tags:
  - jquery
  - selection
created_at: "2023-12-04"

---

# Pegar o primeiro e o último item com first() e last()

`.first()` e `.last()` reduzem o conjunto ao primeiro e ao último elemento, mantendo o encadeamento.

```html
<ul id="orders">
  <li class="order paid" data-id="1">Pedido 1</li>
  <li class="order pending" data-id="2">Pedido 2</li>
  <li class="order paid" data-id="3">Pedido 3</li>
  <li class="order canceled" data-id="4"><span class="tag">x</span>Pedido 4</li>
</ul>
```

```js
$("li").first().text(); // "Pedido 1"
$("li").last().text();  // "xPedido 4"

$("li.paid").last().addClass("recent");   // o Pedido 3
```

Combinados com um filtro, ajudam a achar o último item que atende a uma condição:

```js
$("li").filter(".paid").last().data("id"); // 3
```

O último elemento de um conjunto vazio resulta em outro conjunto vazio, então não dá erro:

```js
$("li.refunded").last().length; // 0
```
