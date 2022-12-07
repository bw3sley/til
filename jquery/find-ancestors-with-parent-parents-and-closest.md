---
title: "Subir na árvore do DOM com parent(), parents() e closest()"
author: "bw3sley"
slug: "find-ancestors-with-parent-parents-and-closest"
tags:
  - jquery
  - traversal
created_at: "2022-12-06"

---

# Subir na árvore do DOM com parent(), parents() e closest()

Os três métodos sobem na árvore, mas com alcances diferentes.

```html
<div id="card">
  <div class="inner">
    <button id="btn">Ok</button>
  </div>
</div>
```

```js
$("#btn").parent().attr("class");   // "inner" (só o pai direto)

$("#btn").parents().map((i, el) => el.id || el.tagName.toLowerCase()).get();
// ["div", "card", "body", "html"] (todos os ancestrais, do mais próximo ao mais distante)

$("#btn").closest("#card").attr("id"); // "card"
```

- `parent()` olha só um nível acima.
- `parents(seletor)` devolve todos os ancestrais que combinam com o seletor.
- `closest(seletor)` começa no próprio elemento, sobe até achar o primeiro que combina e para. Se nada combinar, retorna um conjunto vazio.

Para tratar cliques em botões dentro de um card, `closest` costuma ser a escolha mais simples:

```js
$(".card").on("click", "button", function () {
  const card = $(this).closest(".card");
  card.addClass("selected");
});
```
