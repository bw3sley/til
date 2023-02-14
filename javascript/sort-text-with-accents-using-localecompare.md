---
title: "Ordenar texto com acento usando `localeCompare`"
author: "bw3sley"
slug: "sort-text-with-accents-using-localecompare"
tags:
  - javascript
  - strings
  - intl

created_at: "2023-02-14"

---

# Ordenar texto com acento usando `localeCompare`

O `sort()` padrão compara pelo código dos caracteres, então letras acentuadas vão para o fim.

## O problema

```js
const clientes = ["Zeca", "Álvaro", "Ana", "Érica", "Bruno"];

[...clientes].sort();
// ["Ana", "Bruno", "Zeca", "Álvaro", "Érica"]
```

## Com `localeCompare`

```js
[...clientes].sort((a, b) => a.localeCompare(b, "pt-BR"));
// ["Álvaro", "Ana", "Bruno", "Érica", "Zeca"]
```

## Números dentro do texto

```js
["pedido 10", "pedido 2", "pedido 1"]
  .sort((a, b) => a.localeCompare(b, "pt-BR", { numeric: true }));
// ["pedido 1", "pedido 2", "pedido 10"]
```

Sem `numeric: true`, "pedido 10" viria antes de "pedido 2".

## Ignorar acento e caixa em comparações

```js
"a".localeCompare("A", "pt-BR", { sensitivity: "base" }); // 0
"a".localeCompare("á", "pt-BR", { sensitivity: "base" }); // 0
```

Retorno `0` significa "iguais" com essa sensibilidade.

Exemplos executados no Node.
