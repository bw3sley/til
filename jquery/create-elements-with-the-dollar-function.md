---
title: "Criar elementos com $() e um objeto de propriedades"
author: "bw3sley"
slug: "create-elements-with-the-dollar-function"
tags:
  - jquery
  - dom
created_at: "2023-09-05"

---

# Criar elementos com $() e um objeto de propriedades

Passando uma tag para `$()`, o jQuery cria o elemento. O segundo argumento, um objeto, define atributos, texto, classes e dados de uma vez, sem precisar escrever HTML em string.

```js
const link = $("<a>", {
  href: "/orders/5",
  text: "Ver pedido <5>",
  class: "btn",
  data: { id: 5 },
});

link[0].outerHTML;
// <a href="/orders/5" class="btn">Ver pedido &lt;5&gt;</a>

link.data("id"); // 5
```

A propriedade `text` insere o conteúdo como texto, então os caracteres especiais são escapados. Com HTML em string, o conteúdo é interpretado:

```js
$("<li>Pedido <b>5</b></li>"); // cria o li e o b
```

No JS puro seriam várias linhas com `createElement`, `setAttribute` e `textContent`. O elemento criado só aparece na página depois de ser inserido, por exemplo com `.appendTo("#orders")`.
