---
title: "Ler JSON com `OPENJSON`"
author: "bw3sley"
slug: "read-json-with-openjson"
tags:
  - mssql
  - sql
  - json
created_at: "2024-09-30"

---

# Ler JSON com `OPENJSON`

O `OPENJSON` transforma um texto JSON em linhas e colunas, para você usar `SELECT`, `JOIN` e `WHERE` em um JSON guardado em uma coluna ou recebido por parâmetro.

## Exemplo: um pedido com itens

```sql
DECLARE @json NVARCHAR(MAX) = N'{
  "pedido": 10,
  "cliente": "Ana",
  "itens": [
    {"sku": "A1", "qtd": 2, "preco": 10.5},
    {"sku": "B2", "qtd": 1, "preco": 99.9}
  ]
}';

SELECT ISJSON(@json) AS valido, JSON_VALUE(@json, '$.cliente') AS cliente;
-- 1, Ana
```

### Sem esquema: chave, valor e tipo

```sql
SELECT [key], value, type FROM OPENJSON(@json);
-- pedido   10    2
-- cliente  Ana   1
-- itens    [{...},{...}]   4
```

O `type` indica o tipo do valor: `1` texto, `2` número, `4` array e `5` objeto.

### Com `WITH`: colunas tipadas

```sql
SELECT *
FROM OPENJSON(@json, '$.itens')
WITH (
  sku   VARCHAR(10)   '$.sku',
  qtd   INT           '$.qtd',
  preco DECIMAL(10,2) '$.preco'
);
-- A1  2  10.50
-- B2  1  99.90
```

### Pedido junto com os itens

```sql
SELECT p.pedido, i.sku, i.qtd
FROM OPENJSON(@json) WITH (pedido INT, itens NVARCHAR(MAX) AS JSON) p
CROSS APPLY OPENJSON(p.itens) WITH (sku VARCHAR(10), qtd INT) i;
-- 10  A1  2
-- 10  B2  1
```

`AS JSON` mantém o pedaço como JSON para o segundo `OPENJSON` abrir.

## Cuidados

- Chave que não existe no JSON vira `NULL`, sem erro: `[{"sku":"A1"},{"qtd":3}]` gera `A1, NULL` e `NULL, 3`.
- JSON inválido gera o erro `13609` ("JSON text is not properly formatted"). Teste antes com `ISJSON`.
- Exige o nível de compatibilidade 130 ou mais.
- Os nomes de chave diferenciam maiúsculas e minúsculas.

Executado no SQL Server 2025 (LocalDB).
