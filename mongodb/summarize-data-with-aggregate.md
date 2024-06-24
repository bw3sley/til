---
title: "Resumir dados no MongoDB com `aggregate`"
author: "bw3sley"
slug: "summarize-data-with-aggregate"
tags:
  - mongodb
  - nosql
  - aggregation
created_at: "2024-06-25"

---

# Resumir dados no MongoDB com `aggregate`

O `aggregate` é o `GROUP BY` do MongoDB. Os documentos passam por uma **sequência de etapas** (*pipeline*), e cada etapa transforma o resultado da anterior: filtrar, agrupar, ordenar, calcular campos.

## Dados de exemplo

```js
// db.pedidos
{ cliente: "Ana",   total: 120.5, status: "pago",      itens: ["A1","B2"], criado_em: ISODate("2024-03-01") }
{ cliente: "Bruno", total: 80,    status: "pendente",  itens: ["C3"],      criado_em: ISODate("2024-03-02") }
{ cliente: "Carla", total: 300,   status: "pago",      itens: ["A1"],      criado_em: ISODate("2024-03-05") }
{ cliente: "Ana",   total: 45,    status: "cancelado", itens: [],          criado_em: ISODate("2024-03-09") }
```

## Total por cliente, ignorando cancelados

```js
db.pedidos.aggregate([
  { $match: { status: { $ne: "cancelado" } } },
  { $group: {
      _id: "$cliente",
      pedidos: { $sum: 1 },
      total_gasto: { $sum: "$total" },
      ticket_medio: { $avg: "$total" },
  } },
  { $sort: { total_gasto: -1 } },
])
// { _id: 'Carla', pedidos: 1, total_gasto: 300,   ticket_medio: 300 }
// { _id: 'Ana',   pedidos: 1, total_gasto: 120.5, ticket_medio: 120.5 }
// { _id: 'Bruno', pedidos: 1, total_gasto: 80,    ticket_medio: 80 }
```

- `$match` filtra (igual ao `find`).
- `$group` agrupa pelo `_id` (aqui, o cliente) e calcula acumuladores: `$sum`, `$avg`, `$max`, `$min`, `$count`.
- `$sort` ordena o resultado.
- `"$cliente"` (com `$`) significa "o valor do campo `cliente`".

## Contar por status

```js
db.pedidos.aggregate([
  { $group: { _id: "$status", n: { $count: {} }, maior: { $max: "$total" } } },
  { $sort: { _id: 1 } },
])
// { _id: 'cancelado', n: 1, maior: 45 }
// { _id: 'pago',      n: 2, maior: 300 }
// { _id: 'pendente',  n: 1, maior: 80 }
```

## Total geral

Com `_id: null`, todos os documentos caem em um único grupo:

```js
db.pedidos.aggregate([{ $group: { _id: null, receita: { $sum: "$total" } } }])
// { _id: null, receita: 545.5 }
```

## Desmontar arrays com `$unwind`

Para contar vendas por item, cada elemento de `itens` precisa virar um documento:

```js
db.pedidos.aggregate([
  { $unwind: "$itens" },
  { $group: { _id: "$itens", vendas: { $sum: 1 } } },
  { $sort: { _id: 1 } },
])
// { _id: 'A1', vendas: 2 }
// { _id: 'B2', vendas: 1 }
// { _id: 'C3', vendas: 1 }
```

O pedido cancelado, com `itens: []`, desaparece após o `$unwind`.

## Receita por mês

```js
db.pedidos.aggregate([
  { $group: {
      _id: { $dateToString: { format: "%Y-%m", date: "$criado_em" } },
      receita: { $sum: "$total" },
  } },
])
// { _id: '2024-03', receita: 545.5 }
```

## Calcular campos com `$project`

```js
db.pedidos.aggregate([
  { $match: { status: "pago" } },
  { $project: { _id: 0, cliente: 1, mes: { $month: "$criado_em" } } },
])
// { cliente: 'Ana',   mes: 3 }
// { cliente: 'Carla', mes: 3 }
```

## A ordem das etapas importa

Filtre **cedo**: um `$match` antes do `$group` processa menos documentos. Um `$match` depois do `$group` filtra o resultado já calculado (um `HAVING`):

```js
db.pedidos.aggregate([
  { $group: { _id: "$cliente", t: { $sum: "$total" } } },
  { $match: { t: { $gt: 100 } } },
  { $sort: { _id: 1 } },
])
// { _id: 'Ana', t: 165.5 }
// { _id: 'Carla', t: 300 }
```

Executado no MongoDB 7.0 (mongosh, em container Docker).
