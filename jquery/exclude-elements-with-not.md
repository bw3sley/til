---
title: "Excluir elementos de um conjunto com not()"
author: "bw3sley"
slug: "exclude-elements-with-not"
tags:
  - jquery
  - selection
created_at: "2022-12-09"

---

# Excluir elementos de um conjunto com not()

`.not()` faz o contrário de `.filter()`: remove do conjunto os elementos que combinam com o seletor ou com a função.

```html
<ul id="orders">
  <li class="order paid" data-id="1">Pedido 1</li>
  <li class="order pending" data-id="2">Pedido 2</li>
  <li class="order paid" data-id="3">Pedido 3</li>
  <li class="order canceled" data-id="4"><span class="tag">x</span>Pedido 4</li>
</ul>
```

```js
$("li").not(".paid").map((i, el) => el.textContent).get();
// ["Pedido 2", "xPedido 4"]  (o span "x" faz parte do texto do Pedido 4)

// Com função: retornar true remove o elemento
$("li").not((index, element) => $(element).hasClass("paid")).length; // 2
```

Também aceita um elemento DOM ou outro objeto jQuery:

```js
$("li").not($("li.canceled")).length; // 3
```

Para aplicar um estilo em todos menos no item atual, é mais direto que `siblings()` quando o conjunto não tem o mesmo pai:

```js
$(".row").not(this).removeClass("open");
```
