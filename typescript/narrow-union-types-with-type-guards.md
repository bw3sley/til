---
title: "Refinar tipos de uma união com type guards"
author: "bw3sley"
slug: "narrow-union-types-with-type-guards"
tags:
  - typescript
  - types
created_at: "2022-09-26"

---

# Refinar tipos de uma união com type guards

Uma verificação como `typeof` permite ao TypeScript identificar o tipo de um valor em cada ramo e liberar as operações compatíveis.

```ts
function formatId(id: string | number): string {
  if (typeof id === "string") {
    return id.toUpperCase();
  }

  return id.toFixed(0);
}
```
