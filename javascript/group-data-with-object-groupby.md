---
title: "Agrupar dados com `Object.groupBy` e `Map.groupBy`"
author: "bw3sley"
slug: "group-data-with-object-groupby"
tags:
  - javascript
  - array
  - object
created_at: "2024-05-02"

---

# Agrupar dados com `Object.groupBy` e `Map.groupBy`

`Object.groupBy` agrupa os itens de uma lista pelo valor que uma função devolve. Substitui o `reduce` que todo mundo escrevia para montar grupos.

## Exemplo

```js
const vendas = [
  { produto: "A1", categoria: "bebidas", valor: 10 },
  { produto: "B2", categoria: "snacks", valor: 5 },
  { produto: "C3", categoria: "bebidas", valor: 7 },
  { produto: "D4", categoria: "limpeza", valor: 20 },
];

const porCategoria = Object.groupBy(vendas, (v) => v.categoria);
// {
//   bebidas: [ { produto: 'A1', ... }, { produto: 'C3', ... } ],
//   snacks:  [ { produto: 'B2', ... } ],
//   limpeza: [ { produto: 'D4', ... } ]
// }
```

A função recebe cada item e devolve a **chave** do grupo. O resultado é um objeto com arrays.

## Totais por grupo

```js
Object.entries(porCategoria).map(([categoria, lista]) => [
  categoria,
  lista.reduce((soma, v) => soma + v.valor, 0),
]);
// [ ['bebidas', 17], ['snacks', 5], ['limpeza', 20] ]
```

## Agrupar por faixa

A chave pode ser calculada:

```js
Object.groupBy([1, 2, 3, 4, 5, 6], (n) => (n % 2 ? "impar" : "par"));
// { impar: [1, 3, 5], par: [2, 4, 6] }
```

## O objeto não tem protótipo

O resultado de `Object.groupBy` é criado com protótipo `null`:

```js
Object.getPrototypeOf(porCategoria); // null
"hasOwnProperty" in porCategoria;    // false
```

Assim, uma categoria chamada `toString` ou `constructor` não colide com métodos herdados. A contrapartida é que o objeto não tem os métodos de `Object.prototype`. Use `Object.entries`, `Object.keys` e `in` normalmente.

## `Map.groupBy`: chaves que não são texto

`Object.groupBy` transforma a chave em texto. Se a chave for outro tipo (um objeto, por exemplo), use `Map.groupBy`:

```js
const faixa = Map.groupBy(vendas, (v) => (v.valor >= 10 ? "alta" : "baixa"));
faixa.get("alta"); // [ {produto: 'A1', ...}, {produto: 'D4', ...} ]

const chave = {};
Map.groupBy([1, 2], () => chave).get(chave); // [1, 2]
```

## Cuidados

- Disponível no Node 21 em diante, Chrome 117, Firefox 119 e Safari 17.4. Em versões mais antigas, use `reduce`.
- Não é um método de `Array` (não existe `vendas.groupBy`), é uma função estática de `Object` e `Map`.
- Os itens dentro de cada grupo ficam na ordem original.

Executado no Node 26.
