---
title: "Transformar linhas em colunas com `PIVOT`"
author: "bw3sley"
slug: "pivot-rows-into-columns-with-pivot"
tags:
  - mssql
  - sql-server
  - reports
created_at: "2024-07-04"

---

# Transformar linhas em colunas com `PIVOT`

`PIVOT` gira os valores de uma coluna para virarem colunas. Serve para relatórios no estilo planilha: um vendedor por linha e um mês por coluna.

## Dados de exemplo

```sql
-- vendas(vendedor, mes, total)
-- Ana   2024-01 100
-- Ana   2024-02 150
-- Ana   2024-02  50
-- Bruno 2024-01  80
-- Bruno 2024-03  60
```

## Consulta

```sql
SELECT vendedor, [2024-01] AS jan, [2024-02] AS fev, [2024-03] AS mar
FROM (SELECT vendedor, mes, total FROM vendas) AS origem
PIVOT (
    SUM(total)
    FOR mes IN ([2024-01], [2024-02], [2024-03])
) AS p;
```

```text
vendedor  jan     fev     mar
Ana       100.00  200.00  NULL
Bruno      80.00  NULL     60.00
```

As três partes do `PIVOT`:

1. `SUM(total)`: a conta feita em cada célula (as duas vendas da Ana em fevereiro viram 200).
2. `FOR mes`: a coluna cujos valores viram colunas.
3. `IN (...)`: a lista **fixa** de valores que viram colunas.

As colunas são fixas. Um mês novo só aparece se for incluído na lista.

## `NULL` onde não houve venda

Troque por zero com `ISNULL` ou `COALESCE`:

```sql
SELECT vendedor,
       ISNULL([2024-01], 0) AS jan,
       ISNULL([2024-02], 0) AS fev,
       ISNULL([2024-03], 0) AS mar
FROM (SELECT vendedor, mes, total FROM vendas) AS origem
PIVOT (SUM(total) FOR mes IN ([2024-01], [2024-02], [2024-03])) AS p;
```

## Alternativa: `SUM(CASE ...)`

O mesmo resultado, sem `PIVOT`:

```sql
SELECT vendedor,
       SUM(CASE WHEN mes = '2024-01' THEN total END) AS jan,
       SUM(CASE WHEN mes = '2024-02' THEN total END) AS fev
FROM vendas
GROUP BY vendedor;
```

É mais longa, mas funciona em qualquer banco e permite usar funções diferentes em cada coluna.

## O caminho de volta: `UNPIVOT`

```sql
SELECT vendedor, mes, total
FROM (SELECT vendedor, [2024-01], [2024-02], [2024-03] FROM relatorio) AS q
UNPIVOT (total FOR mes IN ([2024-01], [2024-02], [2024-03])) AS u;
```

```text
vendedor  mes      total
Ana       2024-01  100.00
Ana       2024-02  200.00
Bruno     2024-01   80.00
Bruno     2024-03   60.00
```

Os `NULL` somem no `UNPIVOT`: não existe a linha `Ana / 2024-03`.

## Cuidados

- Selecione só as colunas necessárias na subconsulta de origem. Colunas a mais viram **linhas extras** no resultado (cada combinação diferente gera uma linha).
- Para colunas dinâmicas (meses que mudam), é preciso montar o SQL em texto e executar com `sp_executesql`.

Executado no SQL Server 2025 (LocalDB), com tabela temporária. No `UNPIVOT`, a consulta de teste usou a própria consulta do `PIVOT` como origem.
