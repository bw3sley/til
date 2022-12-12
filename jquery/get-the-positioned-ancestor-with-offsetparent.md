---
title: "Achar o ancestral posicionado com offsetParent()"
author: "bw3sley"
slug: "get-the-positioned-ancestor-with-offsetparent"
tags:
  - jquery
  - traversal
created_at: "2022-12-12"

---

# Achar o ancestral posicionado com offsetParent()

`.offsetParent()` retorna o ancestral mais próximo que tem `position` diferente de `static`. É a referência usada para calcular posições relativas, como as de `.position()`.

```html
<div id="card" style="position: relative">
  <div class="inner">
    <button id="btn">Ok</button>
  </div>
</div>
```

```js
$("#btn").offsetParent().attr("id"); // "card"
```

A `div.inner` é o pai direto, mas não tem `position`, então é ignorada. O resultado é `#card`. Se nenhum ancestral for posicionado, o retorno é o elemento `html`.

Útil para posicionar um menu flutuante dentro do container certo:

```js
const trigger = $("#btn");
const container = trigger.offsetParent();

$("#menu")
  .appendTo(container)
  .css({ top: trigger.position().top + trigger.outerHeight(), left: trigger.position().left });
```

O resultado depende do layout do navegador. Por isso o exemplo não foi executado no Node.
