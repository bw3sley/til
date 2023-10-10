---
title: "Manter elementos que contêm outros com has()"
author: "bw3sley"
slug: "keep-elements-that-contain-others-with-has"
tags:
  - jquery
  - selection
created_at: "2023-10-10"

---

# Manter elementos que contêm outros com has()

`.has(seletor)` mantém, no conjunto, somente os elementos que têm algum descendente combinando com o seletor.

```html
<ul id="orders">
  <li class="order paid" data-id="1">Pedido 1</li>
  <li class="order pending" data-id="2">Pedido 2</li>
  <li class="order paid" data-id="3">Pedido 3</li>
  <li class="order canceled" data-id="4"><span class="tag">x</span>Pedido 4</li>
</ul>
```

```js
$("li").has(".tag").length; // 1
$("li").has(".tag").text(); // "xPedido 4"
```

Diferente de `.find()`, ele devolve os próprios elementos que contêm o descendente, e não os descendentes.

```js
$("li").find(".tag");  // o span
$("li").has(".tag");   // o li que contém o span
```

Aceita também um elemento DOM no lugar de um seletor. É o equivalente em método ao seletor `:has()`.
