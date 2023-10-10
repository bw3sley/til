---
title: "Remover elementos com remove(), detach() e empty()"
author: "bw3sley"
slug: "remove-elements-with-remove-detach-and-empty"
tags:
  - jquery
  - dom
created_at: "2023-10-09"

---

# Remover elementos com remove(), detach() e empty()

Os três retiram conteúdo da página, mas tratam eventos e dados de formas diferentes.

```js
const item = $("#orders li").last().data("note", "v");

// detach: retira do DOM e MANTÉM eventos e dados
const detached = item.detach();
detached.data("note");        // "v"
detached.appendTo("#orders"); // pode voltar à página como estava

// remove: retira do DOM e DESCARTA eventos e dados
const removed = detached.remove();
removed.data("note");         // undefined

// empty: remove só o conteúdo interno, mantendo o elemento
$("#box").empty();
$("#box").html() === "";      // true
```

- `remove()` é a escolha comum para apagar para sempre.
- `detach()` serve quando o elemento vai voltar depois, por exemplo ao reordenar uma lista longa fora da página para evitar várias atualizações de layout.
- `empty()` limpa o contêiner e libera os dados e eventos dos filhos.

No JS puro, `element.remove()` equivale ao `remove`, mas não limpa dados guardados por bibliotecas.
