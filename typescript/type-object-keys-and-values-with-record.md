---
title: "Tipar chaves e valores de um objeto com Record"
author: "bw3sley"
slug: "type-object-keys-and-values-with-record"
tags:
  - typescript
  - utility-types
created_at: "2022-09-06"

---

# Tipar chaves e valores de um objeto com Record

`Record<Keys, Type>` cria um tipo de objeto a partir de um conjunto de chaves e do tipo de seus valores. Quando as chaves são uma união de literais, cada uma delas é obrigatória.

```ts
type Status = "pending" | "done";

const labels: Record<Status, string> = {
  pending: "Pendente",
  done: "Concluído",
};
```

Nesse exemplo, o TypeScript exige as duas chaves e verifica se seus valores são strings.
