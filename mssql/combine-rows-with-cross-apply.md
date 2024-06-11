---
title: "Usar uma subconsulta por linha com `CROSS APPLY`"
author: "bw3sley"
slug: "combine-rows-with-cross-apply"
tags:
  - mssql
  - sql-server
  - joins
created_at: "2024-06-13"

---

# Usar uma subconsulta por linha com `CROSS APPLY`

`CROSS APPLY` executa uma subconsulta **para cada linha** da tabela da esquerda, e a subconsulta pode usar as colunas dessa linha. Um `JOIN` comum não permite isso.

## Dados de exemplo

```sql
-- clientes: 1 Ana, 2 Bruno, 3 Carla (sem pedidos)
-- pedidos(id, cli_id, total, criado):
--   1 Ana   120.00 2024-03-01
--   2 Ana    45.00 2024-03-09
--   3 Ana   300.00 2024-03-20
--   4 Bruno  80.00 2024-03-02
--   5 Bruno  15.00 2024-03-10
```

## Os 2 pedidos mais recentes de cada cliente

Com `JOIN`, é preciso `ROW_NUMBER` e uma subconsulta extra. Com `CROSS APPLY`:

```sql
SELECT c.nome, u.id AS pedido, u.total
FROM clientes AS c
CROSS APPLY (
    SELECT TOP (2) p.id, p.total
    FROM pedidos AS p
    WHERE p.cli_id = c.id          -- usa a coluna da linha de fora
    ORDER BY p.criado DESC
) AS u
ORDER BY c.nome, u.id DESC;
```

```text
nome   pedido  total
Ana    3       300.00
Ana    2        45.00
Bruno  5        15.00
Bruno  4        80.00
```

O `TOP (2)` com `ORDER BY` roda **uma vez por cliente**.

## `OUTER APPLY`: manter quem não tem resultado

O `CROSS APPLY` funciona como `INNER JOIN`: a Carla, sem pedidos, some. O `OUTER APPLY` funciona como `LEFT JOIN`:

```sql
SELECT c.nome, u.id AS maior_pedido
FROM clientes AS c
OUTER APPLY (
    SELECT TOP (1) p.id
    FROM pedidos AS p
    WHERE p.cli_id = c.id
    ORDER BY p.total DESC
) AS u;
```

```text
nome   maior_pedido
Ana    3
Bruno  4
Carla  NULL
```

Com `CROSS APPLY` no lugar, a Carla não aparece.

## Reaproveitar um cálculo

`CROSS APPLY` também serve para dar nome a uma expressão e usá-la várias vezes:

```sql
SELECT c.nome, x.total_com_imposto, x.faixa
FROM (
    SELECT cl.nome, SUM(p.total) AS t
    FROM clientes cl JOIN pedidos p ON p.cli_id = cl.id
    GROUP BY cl.nome
) AS c
CROSS APPLY (
    SELECT c.t * 1.1 AS total_com_imposto,
           CASE WHEN c.t >= 300 THEN 'alta' ELSE 'normal' END AS faixa
) AS x;
```

```text
nome   total_com_imposto  faixa
Ana    511.500            alta
Bruno  104.500            normal
```

## Quando usar

- "Top N por grupo" (os últimos pedidos de cada cliente).
- Chamar uma função que devolve uma tabela e recebe uma coluna da linha de fora.
- Evitar repetir uma expressão longa no `SELECT`, no `WHERE` e no `ORDER BY`.

## Cuidados

- É específico do T-SQL (SQL Server). No PostgreSQL e no MySQL, o equivalente é `LATERAL`.
- Para tabelas grandes, confira o plano de execução: a subconsulta roda uma vez por linha.

Executado no SQL Server 2025 (LocalDB), com tabelas temporárias e os dados citados.
