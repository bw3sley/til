---
title: "Restringir um tipo genérico com extends"
author: "bw3sley"
slug: "constrain-generic-types-with-extends"
tags:
  - typescript
  - generics
created_at: "2022-09-12"

---

# Restringir um tipo genérico com extends

Uma restrição com `extends` exige que o tipo recebido tenha as propriedades necessárias à função.

```ts
function getName<T extends { name: string }>(item: T): string {
  return item.name;
}

getName({ name: "Ana", age: 30 }); // "Ana"
// getName({ age: 30 }); // erro: falta name
```
