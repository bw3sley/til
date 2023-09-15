---
title: "Escolher entre attr() e prop()"
author: "bw3sley"
slug: "use-attr-and-prop-for-the-right-purpose"
tags:
  - jquery
  - dom
created_at: "2023-09-14"

---

# Escolher entre attr() e prop()

`.attr()` lê e escreve **atributos do HTML**. `.prop()` lê e escreve **propriedades do elemento DOM**, que refletem o estado atual.

```html
<input id="paid" type="checkbox" checked>
<a id="lnk" href="/orders">Ver</a>
```

```js
$("#paid").attr("checked");   // "" (o atributo existe; é texto, não booleano)
$("#paid").prop("checked");   // true

$("#paid").prop("checked", false);

$("#paid").attr("checked");   // "" (o atributo do HTML não mudou)
$("#paid").prop("checked");   // false (estado atual)
```

Regra prática:

- Para estado de formulário (`checked`, `disabled`, `selected`), use `.prop()`.
- Para valores escritos no HTML (`href`, `data-*`, `title`), use `.attr()`.

Nos links, os dois retornam coisas diferentes no navegador: `attr("href")` devolve o que está escrito (`/orders`) e `prop("href")` devolve a URL completa resolvida. Esse último caso depende do navegador e não foi executado aqui.

No JS puro, `getAttribute` e `setAttribute` correspondem ao `attr`, e o acesso direto, como `input.checked`, corresponde ao `prop`.
