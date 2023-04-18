---
title: "Ordenar e alterar arrays sem mutar o original"
author: "bw3sley"
slug: "sort-and-change-arrays-without-mutating-them"
tags:
  - javascript
  - arrays
  - immutability
created_at: "2023-04-18"

---

# Ordenar e alterar arrays sem mutar o original

`sort()` e `reverse()` alteram o array original. As versões novas, `toSorted()`, `toReversed()` e `with()`, devolvem uma cópia.

## O problema do `sort()`

```js
const pedidos = [
  { id: 1, cliente: "Ana", total: 120 },
  { id: 2, cliente: "Bruno", total: 80 },
  { id: 3, cliente: "Carla", total: 200 },
];

const ordenado = pedidos.sort((a, b) => b.total - a.total);

ordenado === pedidos;        // true: é o mesmo array
pedidos.map((p) => p.id);    // [3, 1, 2]: o original mudou
```

Em React, mutar um array do estado causa bugs difíceis de achar.

## `toSorted()`

```js
const maiores = pedidos.toSorted((a, b) => b.total - a.total);

maiores.map((p) => p.id);   // [3, 1, 2]
pedidos.map((p) => p.id);   // [1, 2, 3]: o original ficou como estava
```

## `toReversed()` e `with()`

```js
const nums = [1, 2, 3];

nums.toReversed();  // [3, 2, 1]
nums.with(1, 99);   // [1, 99, 3]: troca o item do índice 1
nums;               // [1, 2, 3]
```

`with()` serve para atualizar um item sem mutar, que é o que o React pede.

## Índice inválido

```js
nums.with(10, 1);
// RangeError: Invalid index : 10
```

Diferente de `nums[10] = 1`, que cria um buraco no array, `with()` lança erro.

## Suporte

Chegaram juntos com o Node 20. Em ambientes mais antigos, use `[...arr].sort()` ou `arr.slice().sort()`.

Exemplos executados no Node.
