---
title: "Alterar classes com addClass(), removeClass() e toggleClass()"
author: "bw3sley"
slug: "change-classes-with-addclass-removeclass-and-toggleclass"
tags:
  - jquery
  - dom
created_at: "2023-09-21"

---

# Alterar classes com addClass(), removeClass() e toggleClass()

Os três métodos aceitam várias classes separadas por espaço e funcionam em todos os elementos do conjunto.

```js
const field = $("#name");

field.addClass("a b");     // adiciona duas classes
field.removeClass("a");    // remove só a "a"
field.attr("class");       // "b"

field.hasClass("b");       // true
```

`toggleClass` alterna a classe. Com um segundo argumento booleano, ele força a adição ou a remoção, o que evita um `if`:

```js
field.toggleClass("on");           // liga se estava desligada
field.toggleClass("on", false);    // garante que está removida

// Em vez de:
if (paid) card.addClass("paid"); else card.removeClass("paid");

// Pode ser:
card.toggleClass("paid", paid);
```

`removeClass()` sem argumentos remove todas as classes do elemento. No JS puro, o equivalente é `classList.add`, `remove`, `toggle(classe, força)` e `contains`.
