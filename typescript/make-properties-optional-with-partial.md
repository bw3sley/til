---
title: "Tornar propriedades opcionais com Partial"
author: "bw3sley"
slug: "make-properties-optional-with-partial"
tags:
  - typescript
  - utility-types
created_at: "2022-09-07"

---

# Tornar propriedades opcionais com Partial

`Partial<T>` cria um tipo com as propriedades de `T` opcionais. Isso permite receber apenas os campos que serão alterados.

```ts
type User = { name: string; age: number };

function updateUser(user: User, changes: Partial<User>): User {
  return { ...user, ...changes };
}

const user = updateUser({ name: "Ana", age: 30 }, { age: 31 });
```

`Partial` atua nas propriedades do primeiro nível; objetos aninhados não são convertidos recursivamente.
