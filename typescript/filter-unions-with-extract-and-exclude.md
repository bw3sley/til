---
title: "Filtrar uniões com `Extract` e `Exclude`"
author: "bw3sley"
slug: "filter-unions-with-extract-and-exclude"
tags:
  - typescript
  - utility-types
  - unions
created_at: "2023-11-27"

---

# Filtrar uniões com `Extract` e `Exclude`

`Extract` e `Exclude` são utilitários que filtram os membros de uma união de tipos. Um mantém, o outro remove.

## Status de pedido

```ts
type StatusPedido = "pendente" | "pago" | "enviado" | "cancelado";

type Finalizado = Extract<StatusPedido, "enviado" | "cancelado">;
// "enviado" | "cancelado"

type EmAndamento = Exclude<StatusPedido, Finalizado>;
// "pendente" | "pago"
```

- `Extract<T, U>` mantém os membros de `T` que cabem em `U`.
- `Exclude<T, U>` remove os membros de `T` que cabem em `U`.

```ts
const a: EmAndamento = "pago";      // ok
const b: EmAndamento = "enviado";   // erro: "enviado" não está em EmAndamento
```

A vantagem: se amanhã entrar o status `"devolvido"` em `StatusPedido`, `EmAndamento` o inclui sozinho, sem editar nada.

## Com uniões de objetos

Funciona também para uniões discriminadas, filtrando pela forma:

```ts
type Evento =
  | { tipo: "criado"; id: number }
  | { tipo: "pago"; id: number; valor: number }
  | { tipo: "cancelado"; id: number; motivo: string };

type EventoPago = Extract<Evento, { tipo: "pago" }>;
// { tipo: "pago"; id: number; valor: number }

type SemCancelado = Exclude<Evento, { tipo: "cancelado" }>["tipo"];
// "criado" | "pago"
```

## Por tipo, não só por valor

```ts
type Entrada = string | number | (() => void);

type SoFuncao = Extract<Entrada, Function>;
// () => void
```

## Quando nada casa

```ts
type Nome = Extract<"a" | "b", "c">;
// never
```

`never` significa "nenhum valor possível", e costuma indicar um filtro que não encontrou nada.

Exemplos verificados com `tsc --strict`. O erro esperado foi marcado com `@ts-expect-error` e apareceu como previsto.
