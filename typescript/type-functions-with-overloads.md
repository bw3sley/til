---
title: "Descrever funções com overloads"
author: "bw3sley"
slug: "type-functions-with-overloads"
tags:
  - typescript
  - functions
created_at: "2022-11-28"

---

# Descrever funções com overloads

Um overload declara várias assinaturas de uma mesma função, ligando os tipos de entrada ao de saída.

```ts
function parse(value: string): number;
function parse(value: number): string;
function parse(value: string | number): number | string {
  return typeof value === "string" ? Number(value) : String(value);
}

const a: number = parse("5");
const b: string = parse(5);
```

As duas primeiras linhas são as assinaturas visíveis, e a terceira é a implementação, que **não** é visível para quem chama. Sem overloads, `parse` retornaria `number | string` sempre.

Quando só o retorno muda conforme o argumento, um tipo condicional ou genérico às vezes é mais simples. Overloads são úteis quando as combinações de argumentos são claras e poucas. Conferido com `tsc --strict`.
