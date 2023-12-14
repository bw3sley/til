---
title: "Evitar conflito com outras bibliotecas usando $.noConflict()"
author: "bw3sley"
slug: "avoid-conflicts-with-noconflict"
tags:
  - jquery
  - utilities
created_at: "2023-12-14"

---

# Evitar conflito com outras bibliotecas usando $.noConflict()

Outras bibliotecas também usam o `$`. `$.noConflict()` devolve o `$` à biblioteca anterior e permite usar `jQuery` ou um alias.

```html
<script src="outra-biblioteca.js"></script> <!-- define $ -->
<script src="jquery.js"></script>           <!-- sobrescreve $ -->

<script>
  const jq = jQuery.noConflict();

  // $ voltou a ser o da outra biblioteca
  jq("#orders li").length;
</script>
```

Para continuar usando `$` apenas dentro de um bloco, use uma função que o recebe como parâmetro:

```js
jQuery.noConflict();

(function ($) {
  $("#orders li").addClass("ready");
})(jQuery);
```

Com `noConflict(true)`, a própria variável `jQuery` também é devolvida, útil quando duas versões do jQuery precisam coexistir.
