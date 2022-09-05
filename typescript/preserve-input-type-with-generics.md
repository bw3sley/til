---
title: "Preservar o tipo de entrada de uma função com generics"
author: "bw3sley"
slug: "preserve-input-type-with-generics"
tags:
  - typescript
  - generics
created_at: "2022-09-05"

---

# Preservar o tipo de entrada de uma função com generics

Um parâmetro de tipo, como `T`, permite relacionar o tipo recebido ao tipo retornado. O TypeScript pode inferir `T` a partir do argumento, sem precisar informá-lo em cada chamada.

```ts
function wrap<T>(value: T): T[] {
  return [value];
}

const names = wrap("Ana"); // string[]
const ages = wrap(30); // number[]
```

Assim, a mesma função aceita tipos diferentes sem perder a informação sobre o tipo dos elementos retornados.
