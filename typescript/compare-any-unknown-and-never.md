---
title: "Diferenciar any, unknown e never"
author: "bw3sley"
slug: "compare-any-unknown-and-never"
tags:
  - typescript
  - types
created_at: "2022-09-26"

---

# Diferenciar any, unknown e never

`any` permite operações sem verificá-las; `unknown` aceita valores variados, mas exige verificar o tipo antes de muitas operações. Já `never` representa valores que não podem ocorrer, como o retorno normal de uma função que sempre lança um erro.

```ts
function example(a: any, b: unknown): void {
  a.toUpperCase(); // permitido pelo TypeScript, mas pode falhar
  if (typeof b === "string") {
    b.toUpperCase(); // seguro após a verificação
  }
}

function fail(message: string): never {
  throw new Error(message);
}
```
