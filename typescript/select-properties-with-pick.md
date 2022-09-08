---
title: "Selecionar propriedades de um tipo com Pick"
author: "bw3sley"
slug: "select-properties-with-pick"
tags:
  - typescript
  - utility-types
created_at: "2022-09-08"

---

# Selecionar propriedades de um tipo com Pick

`Pick<T, K>` cria um tipo com as propriedades de `T` selecionadas em `K`.

```ts
type User = { id: number; name: string; email: string };
type UserPreview = Pick<User, "id" | "name">;

const preview: UserPreview = { id: 1, name: "Ana" };
```
