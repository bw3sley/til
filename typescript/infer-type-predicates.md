---
title: "Filtrar com `filter` sem perder o tipo (type predicates inferidos)"
author: "bw3sley"
slug: "infer-type-predicates"
tags:
  - typescript
  - type-guards
  - arrays
created_at: "2024-06-20"

---

# Filtrar com `filter` sem perder o tipo (type predicates inferidos)

Até o TypeScript 5.4, `lista.filter(x => x !== null)` continuava com o tipo `(T | null)[]`, e era preciso escrever uma função de guarda (`x is T`). A partir do **5.5**, o compilador infere esse predicado sozinho.

## Antes (TypeScript 5.4 ou anterior)

```ts
type Pedido = { id: number; total: number };
const dados: (Pedido | null)[] = [{ id: 1, total: 10 }, null, { id: 2, total: 20 }];

const validos = dados.filter((p) => p !== null);
// tipo: (Pedido | null)[]   ← o null continuava no tipo

validos.reduce((s, p) => s + p.total, 0);
// Erro: 'p' is possibly 'null'
```

A solução era um predicado manual:

```ts
const validos = dados.filter((p): p is Pedido => p !== null);
```

## Agora (TypeScript 5.5)

```ts
const validos = dados.filter((p) => p !== null);
// tipo: Pedido[]

const soma: number = validos.reduce((s, p) => s + p.total, 0);   // OK
```

O compilador percebeu que a função devolve `true` **se, e somente se**, `p` não é `null`, e tratou a função como `(p): p is Pedido`.

## Funciona com `typeof`

```ts
const mistos: (string | number)[] = ["a", 1, "b"];
const textos = mistos.filter((d) => typeof d === "string");
const t: string[] = textos;   // OK
```

## Quando a inferência **não** acontece

O predicado só é inferido se a resposta `false` significar "**não é** o tipo". Se a função aceita mais casos, o compilador não arrisca:

```ts
const temTotal = (p: Pedido | null) => p !== null && p.total > 0;
const comTotal = dados.filter(temTotal);
const x: Pedido[] = comTotal;
// Erro: Type '(Pedido | null)[]' is not assignable to type 'Pedido[]'
```

Aqui, `false` pode significar "é `null`" ou "o total é zero", e nesse segundo caso `p` ainda é um `Pedido`. Sem como saber, o tipo não é estreitado. A saída é escrever o predicado à mão:

```ts
const temTotal = (p: Pedido | null): p is Pedido => p !== null && p.total > 0;
```

(E aí o compilador confia em você: esse predicado diria que um pedido com total zero "não é Pedido", o que não é verdade. Use predicados manuais com cuidado.)

Outros casos sem inferência:

```ts
const mistos: (string | number)[] = ["a", 1, "b"];

mistos.filter((d) => d !== 1);     // continua (string | number)[]
mistos.filter((d) => !!d);         // continua (string | number)[]
```

## Cuidados

- Só vale a partir do TypeScript 5.5 (junho de 2024).
- As mensagens de erro e os casos "estreitados" foram confirmados com o `tsc` 7.1 em modo `--strict`. O comportamento do TypeScript 5.4 (o "Antes") vem da documentação e não foi executado.
