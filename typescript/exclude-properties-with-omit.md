---
title: "Excluir propriedades de um tipo com Omit"
author: "bw3sley"
slug: "exclude-properties-with-omit"
tags:
  - typescript
  - utility-types
created_at: "2022-09-09"

---

# Excluir propriedades de um tipo com Omit

`Omit<T, K>` cria um tipo com as propriedades de `T`, exceto as chaves indicadas em `K`.

```ts
type User = { id: number; name: string; email: string };
type NewUser = Omit<User, "id">;

const user: NewUser = { name: "Ana", email: "ana@example.com" };
```

Isso altera apenas a verificação de tipos; não remove propriedades de um objeto em tempo de execução.
