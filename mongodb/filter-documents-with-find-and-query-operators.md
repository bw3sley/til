---
title: "Filtrar documentos no MongoDB com `find` e operadores de consulta"
author: "bw3sley"
slug: "filter-documents-with-find-and-query-operators"
tags:
  - mongodb
  - nosql
  - query
created_at: "2024-04-24"

---

# Filtrar documentos no MongoDB com `find` e operadores de consulta

No MongoDB, cada registro é um documento (parecido com um objeto JSON) dentro de uma *collection*. O `find` busca documentos por um filtro, e os operadores com `$` fazem as comparações.

## Dados de exemplo

```js
use loja

db.pedidos.insertMany([
  { cliente: "Ana",   total: 120.5, status: "pago",      itens: ["A1", "B2"], criado_em: new Date("2024-03-01") },
  { cliente: "Bruno", total: 80,    status: "pendente",  itens: ["C3"],       criado_em: new Date("2024-03-02") },
  { cliente: "Carla", total: 300,   status: "pago",      itens: ["A1"],       criado_em: new Date("2024-03-05"), cupom: "BF10" },
  { cliente: "Ana",   total: 45,    status: "cancelado", itens: [],           criado_em: new Date("2024-03-09") },
])
```

Os documentos não precisam ter os mesmos campos. Só a Carla tem `cupom`.

## Comparação

O segundo argumento do `find` é a **projeção**: `1` mostra o campo, `0` esconde.

```js
db.pedidos.find({ total: { $gt: 100 } }, { cliente: 1, total: 1, _id: 0 })
// { cliente: 'Ana', total: 120.5 }
// { cliente: 'Carla', total: 300 }
```

Operadores: `$gt`, `$gte`, `$lt`, `$lte`, `$ne` (diferente) e `$eq`.

## Lista de valores com `$in`

```js
db.pedidos.find({ status: { $in: ["pago", "pendente"] } }, { cliente: 1, status: 1, _id: 0 })
// Ana (pago), Bruno (pendente), Carla (pago)
```

## E e OU

Vários campos no mesmo filtro são combinados com **E**:

```js
db.pedidos.find({ status: "pago", total: { $gte: 200 } }, { cliente: 1, _id: 0 })
// { cliente: 'Carla' }
```

Para **OU**, use `$or` com uma lista:

```js
db.pedidos.find({ $or: [{ total: { $lt: 50 } }, { status: "pendente" }] }, { cliente: 1, _id: 0 })
// { cliente: 'Bruno' }
// { cliente: 'Ana' }
```

## Campos que podem não existir

```js
db.pedidos.find({ cupom: { $exists: true } }, { cliente: 1, cupom: 1, _id: 0 })
// { cliente: 'Carla', cupom: 'BF10' }
```

## Arrays

Filtrar por um valor em um campo array procura o valor **dentro** do array:

```js
db.pedidos.find({ itens: "A1" }, { cliente: 1, _id: 0 })
// Ana e Carla

db.pedidos.find({ itens: { $size: 0 } }, { cliente: 1, _id: 0 })
// { cliente: 'Ana' }   (o pedido cancelado, sem itens)
```

## Datas, ordem e limite

```js
db.pedidos
  .find({ criado_em: { $gte: new Date("2024-03-05") } }, { cliente: 1, _id: 0 })
  .sort({ criado_em: -1 })

db.pedidos.find({}, { cliente: 1, total: 1, _id: 0 }).sort({ total: -1 }).limit(2)
// { cliente: 'Carla', total: 300 }
// { cliente: 'Ana', total: 120.5 }

db.pedidos.countDocuments({ status: "pago" })  // 2
```

Use `sort({ campo: -1 })` para ordem decrescente e `1` para crescente.

## Erro comum na projeção

Não dá para misturar mostrar e esconder campos, exceto o `_id`:

```js
db.pedidos.find({}, { cliente: 1, total: 0 })
// MongoServerError: Cannot do exclusion on field total in inclusion projection
```

Executado no MongoDB 7.0 (mongosh, em container Docker).
