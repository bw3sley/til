---
title: "Restringir nomes de propriedades com keyof"
author: "bw3sley"
slug: "restrict-property-names-with-keyof"
tags:
  - typescript
  - types
created_at: "2022-09-13"

---

# Restringir nomes de propriedades com keyof

`keyof` produz uma união das chaves de um tipo. Ela pode restringir um parâmetro aos nomes de propriedades existentes.

```ts
type User = { name: string; age: number };

function readUserField(user: User, key: keyof User) {
  return user[key];
}

readUserField({ name: "Ana", age: 30 }, "name"); // "Ana"
// readUserField({ name: "Ana", age: 30 }, "email"); // erro
```
