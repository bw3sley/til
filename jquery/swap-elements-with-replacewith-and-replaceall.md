---
title: "Trocar elementos com replaceWith() e replaceAll()"
author: "bw3sley"
slug: "swap-elements-with-replacewith-and-replaceall"
tags:
  - jquery
  - dom
created_at: "2023-10-18"

---

# Trocar elementos com replaceWith() e replaceAll()

```html
<ul id="orders">
  <li class="order" data-id="1">Pedido 1</li>
  <li class="order" data-id="2">Pedido 2</li>
</ul>
```

```js
// replaceWith: o alvo vem antes
$("#orders li").first().replaceWith("<li>Pedido 1 (atualizado)</li>");

// replaceAll: o novo conteúdo vem antes, o alvo depois
$("<li>Cancelado</li>").replaceAll("#orders li:last");
```

Os dois fazem a mesma troca e só invertem a leitura. O elemento substituído é removido do DOM junto com seus eventos e dados.

`replaceWith` aceita função, útil para trocar cada elemento com base no seu conteúdo:

```js
$("li").replaceWith(function () {
  return "<li class='done'>" + $(this).text() + "</li>";
});
```

O retorno de `replaceWith` é o conjunto **original**, já fora da página, e não o novo elemento. No JS puro, o equivalente é `element.replaceWith(novo)`.
