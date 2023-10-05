---
title: "Diferenciar find() e children()"
author: "bw3sley"
slug: "find-descendants-with-find-and-children"
tags:
  - jquery
  - traversal
created_at: "2023-10-05"

---

# Diferenciar find() e children()

`.children()` olha apenas os filhos diretos. `.find()` procura em todos os níveis abaixo.

```html
<ul id="orders">
  <li class="order paid" data-id="1">Pedido 1</li>
  <li class="order pending" data-id="2">Pedido 2</li>
  <li class="order paid" data-id="3">Pedido 3</li>
  <li class="order canceled" data-id="4"><span class="tag">x</span>Pedido 4</li>
</ul>
```

```js
$("#orders").children().length;        // 4 (os li)
$("#orders").children(".tag").length;  // 0 (o span não é filho direto do ul)
$("#orders").find(".tag").length;      // 1 (o span, dentro do Pedido 4)
```

`find` exige um seletor, enquanto `children` pode ser usado sem nenhum. Para buscar todos os descendentes, o seletor `*` funciona:

```js
$("#orders").find("*").length; // 5 (4 li + 1 span)
```

Prefira `children` quando só os filhos diretos importam: ele percorre menos elementos.
