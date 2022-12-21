---
title: "Escolher tipos com tipos condicionais"
author: "bw3sley"
slug: "choose-types-with-conditional-types"
tags:
  - typescript
  - conditional-types
created_at: "2022-12-21"

---

# Escolher tipos com tipos condicionais

Um tipo condicional usa `extends` como um `if`: `T extends U ? X : Y`.

```ts
type IsString<T> = T extends string ? "yes" : "no";

const a: IsString<"a"> = "yes";
const b: IsString<1> = "no";

const c: IsString<1> = "yes";
// Erro: Type '"yes"' is not assignable to type '"no"'.
```

Com uniões, o tipo condicional é aplicado a cada membro separadamente (distributivo):

```ts
type NonNull<T> = T extends null | undefined ? never : T;

type Name = NonNull<string | null>;  // string
```

É assim que `NonNullable`, `Exclude` e `Extract` funcionam por dentro. Para impedir a distribuição, envolva em colchetes: `[T] extends [U]`. Conferido com `tsc --strict`.
