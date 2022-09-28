---
title: "Verificar todos os casos de uma união com never"
author: "bw3sley"
slug: "check-exhaustive-unions-with-never"
tags:
  - typescript
  - types
created_at: "2022-09-27"

---

# Verificar todos os casos de uma união com never

Após tratar todos os valores de uma união, o tipo restante é `never`. Atribuí-lo a uma variável desse tipo faz o compilador sinalizar um caso novo que tenha ficado sem tratamento.

```ts
type Status = "pending" | "done";

function label(status: Status): string {
  switch (status) {
    case "pending": return "Pendente";
    case "done": return "Concluído";
    default: {
      const unhandled: never = status;
      return unhandled;
    }
  }
}
```
