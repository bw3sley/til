---
title: "Verificar um valor unknown antes de usá-lo"
author: "bw3sley"
slug: "check-unknown-before-using-a-value"
tags:
  - typescript
  - types
created_at: "2022-09-27"

---

# Verificar um valor unknown antes de usá-lo

`unknown` permite receber um valor de tipo ainda desconhecido. Antes de chamar métodos específicos, refine o tipo com uma verificação.

```ts
function normalize(value: unknown): string {
  if (typeof value === "string") {
    return value.trim();
  }

  return "";
}
```
