---
title: "Inserir elementos com append(), prepend(), before() e after()"
author: "bw3sley"
slug: "insert-elements-with-append-prepend-before-and-after"
tags:
  - jquery
  - dom
created_at: "2023-09-05"

---

# Inserir elementos com append(), prepend(), before() e after()

```html
<ul id="orders">
  <li class="order" data-id="1">Pedido 1</li>
  <li class="order" data-id="2">Pedido 2</li>
</ul>
```

```js
const list = $("#orders");

list.append("<li>Pedido 3</li>");    // no fim, dentro do ul
list.prepend("<li>Pedido 0</li>");   // no começo, dentro do ul

$("li").eq(1).before("<li>antes</li>");  // fora do item, antes dele
$("li").eq(1).after("<li>depois</li>");  // fora do item, depois dele
```

Resultado: `Pedido 0`, `antes`, `Pedido 1`, `depois`, `Pedido 2`, `Pedido 3`.

- `append` e `prepend` inserem **dentro** do elemento.
- `before` e `after` inserem **ao lado** dele.
- Cada um tem a versão inversa, que muda o que é retornado: `$("<li>").appendTo(list)` retorna o item inserido, enquanto `list.append("<li>")` retorna a lista. Escolha conforme o que for encadear.

Se o argumento for um elemento que já está na página, ele é movido, não copiado:

```js
list.append(list.children().first()); // o primeiro item vai para o fim
```

No JS puro, o equivalente é `append`, `prepend`, `before` e `after` do DOM, que aceitam nós e textos, mas não strings de HTML (para isso, `insertAdjacentHTML`).
