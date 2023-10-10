---
title: "Envolver elementos com wrap(), wrapAll() e unwrap()"
author: "bw3sley"
slug: "wrap-elements-with-wrap-wrapall-and-unwrap"
tags:
  - jquery
  - dom
created_at: "2023-10-09"

---

# Envolver elementos com wrap(), wrapAll() e unwrap()

```html
<ul id="orders">
  <li class="order" data-id="1">Pedido 1</li>
  <li class="order" data-id="2">Pedido 2</li>
</ul>
```

```js
// wrap: envolve CADA elemento em uma cópia do contêiner
$("#orders li").first().wrap("<section></section>");
// <ul><section><li>Pedido 1</li></section><li>Pedido 2</li></ul>

// wrapAll: envolve TODOS juntos em um único contêiner
$("#orders li").wrapAll("<div class='group'></div>");
$(".group").children().length; // 2

// unwrap: remove o pai, mantendo os filhos
$(".group li").unwrap();
$(".group").length; // 0
```

Diferença importante: `wrap` cria um envoltório por elemento, enquanto `wrapAll` cria apenas um. Há também `wrapInner`, que envolve o conteúdo interno do elemento.

No JS puro, não existe método pronto: é preciso criar o contêiner, inserir antes do elemento e mover o elemento para dentro dele.
