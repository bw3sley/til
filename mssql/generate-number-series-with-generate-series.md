---
title: "Gerar sequências de números e datas com `GENERATE_SERIES`"
author: "bw3sley"
slug: "generate-number-series-with-generate-series"
tags:
  - mssql
  - sql-server
  - dates
created_at: "2024-04-10"

---

# Gerar sequências de números e datas com `GENERATE_SERIES`

`GENERATE_SERIES` (SQL Server 2022 em diante) gera uma tabela com uma sequência de números. Antes dela, era preciso usar CTE recursiva ou uma tabela de números.

## Sintaxe

```sql
SELECT value FROM GENERATE_SERIES(1, 5);
-- 1, 2, 3, 4, 5
```

O resultado tem sempre uma coluna chamada `value`.

## Passo e ordem decrescente

O terceiro argumento é o passo:

```sql
SELECT value FROM GENERATE_SERIES(0, 10, 5);
-- 0, 5, 10

SELECT value FROM GENERATE_SERIES(5, 1, -2);
-- 5, 3, 1
```

Para ir de trás para frente, o passo precisa ser negativo. Com passo positivo e início maior que o fim, a função não devolve nenhuma linha.

## Gerar uma sequência de datas

Combine com `DATEADD` para ter um dia por linha:

```sql
SELECT CAST(DATEADD(day, value, '2024-03-01') AS date) AS dia
FROM GENERATE_SERIES(0, 4);
-- 2024-03-01
-- 2024-03-02
-- 2024-03-03
-- 2024-03-04
-- 2024-03-05
```

## Caso de uso: relatório sem buracos

Um `GROUP BY` de vendas por dia só mostra os dias que tiveram venda. Para mostrar também os dias sem venda, use a sequência como tabela base:

```sql
SELECT d.dia, COALESCE(SUM(p.total), 0) AS vendido
FROM (
    SELECT CAST(DATEADD(day, value, '2024-03-01') AS date) AS dia
    FROM GENERATE_SERIES(0, 6)
) AS d
LEFT JOIN pedidos AS p ON CAST(p.criado_em AS date) = d.dia
GROUP BY d.dia
ORDER BY d.dia;
```

O `LEFT JOIN` mantém todos os dias da sequência, e o `COALESCE` troca o `NULL` dos dias sem pedido por `0`.

## Cuidados

- Só existe no SQL Server 2022 (nível de compatibilidade 160) ou mais novo. No Azure SQL também.
- Os argumentos precisam ser do mesmo tipo numérico (`int`, `bigint`, `decimal`...).

Executado no SQL Server 2025 (LocalDB). O exemplo do `LEFT JOIN` com a tabela `pedidos` não foi executado.
