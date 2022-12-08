---
title: "Reduzir um conjunto de elementos com filter()"
author: "bw3sley"
slug: "narrow-a-set-with-filter"
tags:
  - jquery
  - selection
created_at: "2022-12-08"

---

# Reduzir um conjunto de elementos com filter()

`.filter()` mantém, dentre os elementos já selecionados, apenas os que combinam com um seletor ou com uma função.

```html
<ul id="orders">
  <li class="order paid" data-id="1">Pedido 1</li>
  <li class="order pending" data-id="2">Pedido 2</li>
  <li class="order paid" data-id="3">Pedido 3</li>
  <li class="order canceled" data-id="4"><span class="tag">x</span>Pedido 4</li>
</ul>
```

```js
// Com seletor
$("li").filter(".paid").length; // 2

// Com função: retornar true mantém o elemento
$("li").filter(function (index, element) {
  return $(element).data("id") > 2;
}).length; // 2 (Pedido 3 e Pedido 4)
```

A diferença para `.find()` é que `filter` age sobre os próprios elementos do conjunto, enquanto `find` procura nos descendentes deles.

```js
$("li").filter(".tag").length; // 0 (nenhum li tem a classe tag)
$("li").find(".tag").length;   // 1 (o span dentro do Pedido 4)
```
