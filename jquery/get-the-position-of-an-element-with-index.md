---
title: "Descobrir a posição de um elemento com index()"
author: "bw3sley"
slug: "get-the-position-of-an-element-with-index"
tags:
  - jquery
  - traversal
created_at: "2023-10-12"

---

# Descobrir a posição de um elemento com index()

`.index()` retorna a posição do elemento entre seus irmãos, começando em zero. Retorna `-1` se não for encontrado.

```html
<ul id="orders">
  <li class="order paid" data-id="1">Pedido 1</li>
  <li class="order pending" data-id="2">Pedido 2</li>
  <li class="order paid" data-id="3">Pedido 3</li>
  <li class="order canceled" data-id="4"><span class="tag">x</span>Pedido 4</li>
</ul>
```

```js
$("li.pending").index();                 // 1

// Informando um elemento ou seletor, procura nele a posição do outro
$("li").index($("li.canceled"));         // 3
$("li").index($("#fora"));               // -1

// O botão é o primeiro filho do pai dele
$("#btn").index();                       // 0
```

Serve, por exemplo, para saber qual aba foi clicada:

```js
$(".tabs li").on("click", function () {
  const position = $(this).index();
  $(".panels > div").hide().eq(position).show();
});
```
