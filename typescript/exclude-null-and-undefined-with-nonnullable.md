---
title: "Excluir null e undefined de um tipo com NonNullable"
author: "bw3sley"
slug: "exclude-null-and-undefined-with-nonnullable"
tags:
  - typescript
  - utility-types
created_at: "2022-09-23"

---

# Excluir null e undefined de um tipo com NonNullable

`NonNullable<T>` remove `null` e `undefined` de um tipo. Com `strictNullChecks` ativado, o tipo resultante não aceita esses valores.

```ts
type SearchResult = string | null | undefined;
type FoundResult = NonNullable<SearchResult>; // string

const result: FoundResult = "encontrado";
// const missing: FoundResult = null; // erro
```

Essa transformação é de tipo; ela não valida valores em tempo de execução.
