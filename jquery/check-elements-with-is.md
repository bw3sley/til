---
title: "Testar um elemento com is()"
author: "bw3sley"
slug: "check-elements-with-is"
tags:
  - jquery
  - selection
created_at: "2023-10-10"

---

# Testar um elemento com is()

`.is()` retorna `true` ou `false` conforme algum elemento do conjunto combine com o seletor, elemento ou função informado. Ele não altera o conjunto.

```html
<ul id="orders">
  <li class="order paid" data-id="1">Pedido 1</li>
  <li class="order pending" data-id="2">Pedido 2</li>
  <li class="order paid" data-id="3">Pedido 3</li>
  <li class="order canceled" data-id="4"><span class="tag">x</span>Pedido 4</li>
</ul>
```

```js
$("li").first().is(".paid");     // true
$("li").first().is(".pending");  // false

// Com vários elementos, basta um combinar
$("li").is(".pending");          // true
```

Muito usado em condicionais, em vez de selecionar de novo:

```js
$("#orders").on("click", "li", function () {
  if ($(this).is(".canceled")) {
    return;
  }

  $(this).addClass("selected");
});
```

Também aceita função e pseudo-seletores:

```js
$("input").is(":checked");
$("li").is((index, element) => $(element).data("id") > 3); // true
```
