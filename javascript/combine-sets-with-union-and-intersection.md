---
title: "Combinar conjuntos com `union`, `intersection` e `difference`"
author: "bw3sley"
slug: "combine-sets-with-union-and-intersection"
tags:
  - javascript
  - set
  - collections
created_at: "2024-07-02"

---

# Combinar conjuntos com `union`, `intersection` e `difference`

Os `Set` ganharam métodos de teoria de conjuntos: `union`, `intersection`, `difference`, `symmetricDifference`, `isSubsetOf`, `isSupersetOf` e `isDisjointFrom`. Antes, cada operação pedia um `filter` ou um laço com `new Set([...a, ...b])`.

## Exemplo: produtos comprados por dois clientes

```js
const ana = new Set(["A1", "B2", "C3"]);
const bruno = new Set(["B2", "C3", "D4"]);

ana.union(bruno);               // Set { 'A1', 'B2', 'C3', 'D4' }  todos os produtos
ana.intersection(bruno);        // Set { 'B2', 'C3' }              comprados pelos dois
ana.difference(bruno);          // Set { 'A1' }                    só a Ana comprou
ana.symmetricDifference(bruno); // Set { 'A1', 'D4' }              comprou só um dos dois
```

Todos devolvem um **novo** `Set`. Os originais não mudam:

```js
const c = new Set([1, 2]);
const d = c.union(new Set([3]));
c.size; // 2
d.size; // 3
```

## Perguntas de sim ou não

```js
new Set(["B2"]).isSubsetOf(ana);       // true   tudo de B2 está em ana
ana.isSupersetOf(new Set(["A1"]));     // true   ana contém A1
ana.isDisjointFrom(new Set(["Z9"]));   // true   não têm nada em comum
```

## O argumento precisa parecer um `Set`

Os métodos aceitam qualquer objeto *set-like*: com `size`, `has()` e `keys()`. Um `Map` serve, mas um **array** não:

```js
new Set([1]).union(new Map([[5, "x"]]));
// Set { 1, 5 }      as chaves do Map entram

new Set([1]).union([2]);
// TypeError: The .size property is NaN
```

Para usar um array, converta antes:

```js
ana.union(new Set(["X"]));
```

## A ordem do resultado

Não dependa da ordem dos elementos de `intersection`. Quando os conjuntos têm tamanhos diferentes, o resultado pode seguir a ordem do menor:

```js
new Set([3, 1, 2]).intersection(new Set([2, 3, 1]));  // Set { 3, 1, 2 }
new Set([1, 2, 3]).intersection(new Set([3, 1]));     // Set { 3, 1 }
```

## Caso de uso real: permissões

```js
const exigidas = new Set(["pedidos:ler", "pedidos:editar"]);
const doUsuario = new Set(["pedidos:ler", "clientes:ler"]);

exigidas.isSubsetOf(doUsuario);       // false
exigidas.difference(doUsuario);       // Set { 'pedidos:editar' }  o que falta
```

## Cuidados

- Disponível no Node 22, Chrome 122, Firefox 127 e Safari 17. Em versões antigas, use `new Set([...a].filter((x) => b.has(x)))`.
- Comparam por igualdade de valor do `Set` (`SameValueZero`): dois objetos diferentes com o mesmo conteúdo **não** são iguais.

Executado no Node 26.
