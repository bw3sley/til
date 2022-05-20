---
title: "Tornar um objeto iterável com Symbol.iterator"
author: "bw3sley"
slug: "make-an-object-iterable-with-symbol-iterator"
tags:
  - javascript
  - iterators
created_at: "2022-05-19"

---

# Tornar um objeto iterável com Symbol.iterator

Um objeto que tem o método `[Symbol.iterator]` funciona com `for...of`, spread e `Array.from`. Com um generator, a implementação fica curta.

```js
class Cart {
  constructor() {
    this.items = ["café", "pão"];
  }

  *[Symbol.iterator]() {
    yield* this.items;
  }
}

const cart = new Cart();

[...cart];                        // ["café", "pão"]

for (const item of cart) {
  console.log(item);              // café, pão
}
```

`yield*` delega a outro iterável. Sem `Symbol.iterator`, usar `for...of` em um objeto comum gera `TypeError: ... is not iterable`. `Symbol` também cria chaves únicas que não colidem com outras propriedades.
