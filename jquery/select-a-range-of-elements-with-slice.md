---
title: "Selecionar um intervalo de elementos com slice()"
author: "bw3sley"
slug: "select-a-range-of-elements-with-slice"
tags:
  - jquery
  - selection
created_at: "2023-12-05"

---

# Selecionar um intervalo de elementos com slice()

`.slice(início, fim)` devolve um subconjunto, como o `slice` de arrays. O fim é exclusivo e números negativos contam a partir do final.

```html
<ul id="orders">
  <li class="order paid" data-id="1">Pedido 1</li>
  <li class="order pending" data-id="2">Pedido 2</li>
  <li class="order paid" data-id="3">Pedido 3</li>
  <li class="order canceled" data-id="4"><span class="tag">x</span>Pedido 4</li>
</ul>
```

```js
$("li").slice(1, 3).length;   // 2 (Pedido 2 e Pedido 3)

$("li").slice(-2).map((i, el) => el.textContent).get();
// ["Pedido 3", "xPedido 4"]
```

Útil para paginação em listas já renderizadas:

```js
const perPage = 2;
const page = 1; // segunda página

$("li").hide().slice(page * perPage, (page + 1) * perPage).show();
```
