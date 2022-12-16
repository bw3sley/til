---
title: "Extrair tipos internos com infer"
author: "bw3sley"
slug: "extract-inner-types-with-infer"
tags:
  - typescript
  - conditional-types
created_at: "2022-12-16"

---

# Extrair tipos internos com infer

`infer` declara uma variável de tipo dentro de um tipo condicional, para capturar uma parte do tipo analisado.

```ts
type ElementOf<T> = T extends (infer U)[] ? U : T;

type A = ElementOf<string[]>;  // string
type B = ElementOf<number>;    // number (não é array, volta o próprio tipo)

type Unwrap<T> = T extends Promise<infer R> ? R : T;

type C = Unwrap<Promise<number>>;  // number
```

O `Awaited`, o `ReturnType` e o `Parameters` são escritos com esse mesmo recurso. Um exemplo próprio:

```ts
type FirstArgument<F> = F extends (first: infer A, ...rest: any[]) => any ? A : never;

type D = FirstArgument<(id: number, name: string) => void>;  // number
```

O `infer` só pode ser usado na parte `extends` de um tipo condicional. Conferido com `tsc --strict`.
