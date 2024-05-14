---
title: "Impedir a inferência de um parâmetro com `NoInfer`"
author: "bw3sley"
slug: "block-inference-with-noinfer"
tags:
  - typescript
  - generics
  - utility-types
created_at: "2024-05-14"

---

# Impedir a inferência de um parâmetro com `NoInfer`

Em funções genéricas, o TypeScript usa **todos** os argumentos para descobrir o tipo `T`. Às vezes isso é indesejado: um argumento "alarga" o tipo e deixa passar um valor inválido. O `NoInfer<T>` (TypeScript 5.4) diz: "use este argumento, mas não para inferir `T`".

## O problema

```ts
function escolher<T extends string>(opcoes: T[], padrao: T): T {
  return padrao;
}

const status = escolher(["pago", "pendente"], "cancelado");
// T vira "pago" | "pendente" | "cancelado"
```

O `"cancelado"` não está na lista de opções, mas o TypeScript aceita. Ele inclui o valor em `T` e nenhum erro aparece.

## A correção com `NoInfer`

```ts
function escolher<T extends string>(opcoes: T[], padrao: NoInfer<T>): T {
  return padrao;
}

escolher(["pago", "pendente"], "pago");       // OK, T = "pago" | "pendente"
escolher(["pago", "pendente"], "cancelado");
// Erro: Argument of type '"cancelado"' is not assignable to
// parameter of type '"pago" | "pendente"'.
```

Agora só `opcoes` define `T`. O `padrao` é verificado contra esse tipo.

## Quando usar

- Valor padrão que precisa ser um dos valores de uma lista.
- Função que recebe o "estado atual" e uma lista de estados possíveis.
- Callbacks que não devem influenciar o tipo do dado principal.

```ts
function criarEtapas<E extends string>(etapas: E[], inicial: NoInfer<E>) {
  return { etapas, atual: inicial };
}

criarEtapas(["rascunho", "enviado", "pago"], "enviado");    // OK
criarEtapas(["rascunho", "enviado", "pago"], "entregue");   // erro
```

## Como o TypeScript trata

`NoInfer<T>` é um tipo especial do compilador. Para quem usa a função, `NoInfer<"a" | "b">` equivale a `"a" | "b"`. A diferença acontece só durante a inferência.

## Cuidados

- Só existe a partir do TypeScript 5.4 (março de 2024).
- Se o parâmetro for a **única** fonte para `T`, `NoInfer` o deixa sem inferência e o tipo cai no limite (`string`). Use-o só quando outro argumento já define `T`.

Verificado com `tsc --strict`. Os dois casos de erro mostrados foram confirmados no compilador.
