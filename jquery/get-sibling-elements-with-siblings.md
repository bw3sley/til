---
title: "Obter elementos irmãos com siblings()"
author: "bw3sley"
slug: "get-sibling-elements-with-siblings"
tags:
  - jquery
  - traversal
created_at: "2022-12-05"

---

# Obter elementos irmãos com siblings()

`.siblings()` retorna os outros elementos que têm o mesmo pai do elemento selecionado, sem incluir ele mesmo. Aceita um seletor para filtrar o resultado.

```html
<ul id="orders">
  <li class="order paid" data-id="1">Pedido 1</li>
  <li class="order pending" data-id="2">Pedido 2</li>
  <li class="order paid" data-id="3">Pedido 3</li>
  <li class="order canceled" data-id="4"><span class="tag">x</span>Pedido 4</li>
</ul>
```

```js
const pending = $("li.pending");

pending.siblings().length;          // 3 (todos os outros pedidos)
pending.siblings(".paid").length;   // 2 (só os pagos)

// Para ir apenas aos vizinhos imediatos:
pending.next().text();              // "Pedido 3"
pending.prev().text();              // "Pedido 1"
pending.nextAll().length;           // 2
```

Um uso comum é destacar o item clicado e limpar o destaque dos demais:

```js
$("#orders").on("click", "li", function () {
  $(this).addClass("active").siblings().removeClass("active");
});
```
