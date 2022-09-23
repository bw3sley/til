---
title: "Impedir reatribuição de propriedades com Readonly"
author: "bw3sley"
slug: "prevent-property-reassignment-with-readonly"
tags:
  - typescript
  - utility-types
created_at: "2022-09-23"

---

# Impedir reatribuição de propriedades com Readonly

`Readonly<T>` cria um tipo cujas propriedades não podem ser reatribuídas pela verificação do TypeScript.

```ts
type User = { name: string };
const user: Readonly<User> = { name: "Ana" };

// user.name = "Bia"; // erro: name é readonly
```

Isso não congela o objeto em tempo de execução nem torna objetos aninhados recursivamente imutáveis.
