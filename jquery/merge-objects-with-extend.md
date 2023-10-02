---
title: "Mesclar objetos com $.extend()"
author: "bw3sley"
slug: "merge-objects-with-extend"
tags:
  - jquery
  - utilities
created_at: "2023-10-02"

---

# Mesclar objetos com $.extend()

`$.extend()` copia as propriedades de um ou mais objetos para o primeiro. É muito usado para combinar opções informadas com valores padrão.

```js
const defaults = { currency: "BRL", nested: { x: 1, y: 2 } };
const options = { nested: { y: 9 } };

// Cópia rasa: nested é substituído por completo
$.extend({}, defaults, options);
// { currency: "BRL", nested: { y: 9 } }

// Cópia profunda: nested é mesclado
$.extend(true, {}, defaults, options);
// { currency: "BRL", nested: { x: 1, y: 9 } }
```

O primeiro argumento é o destino e é alterado. Passar `{}` evita mudar o objeto de padrões:

```js
$.extend(defaults, options) === defaults; // true (defaults foi modificado)
```

Com `true` no início, a mesclagem é profunda. Sem ele, objetos aninhados são trocados por inteiro.
