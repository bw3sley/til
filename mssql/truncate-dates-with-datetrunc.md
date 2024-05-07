---
title: "Truncar datas com `DATETRUNC`"
author: "bw3sley"
slug: "truncate-dates-with-datetrunc"
tags:
  - mssql
  - sql-server
  - dates
created_at: "2024-05-07"

---

# Truncar datas com `DATETRUNC`

`DATETRUNC` (SQL Server 2022 em diante) corta a data no início de uma unidade: do mês, da semana, do dia, da hora. Serve para agrupar vendas por período sem a gambiarra com `CONVERT` ou `DATEADD/DATEDIFF`.

## Unidades

```sql
DECLARE @d datetime2 = '2024-05-15 14:37:22.123';

SELECT
  DATETRUNC(year,    @d) AS ano,        -- 2024-01-01 00:00:00
  DATETRUNC(quarter, @d) AS trimestre,  -- 2024-04-01 00:00:00
  DATETRUNC(month,   @d) AS mes,        -- 2024-05-01 00:00:00
  DATETRUNC(week,    @d) AS semana,     -- 2024-05-12 00:00:00
  DATETRUNC(day,     @d) AS dia,        -- 2024-05-15 00:00:00
  DATETRUNC(hour,    @d) AS hora;       -- 2024-05-15 14:00:00
```

O resultado mantém o tipo da entrada. Com `date`, volta `date`:

```sql
SELECT DATETRUNC(month, CAST('2024-05-15' AS date));  -- 2024-05-01
```

## Relatório de vendas por mês

```sql
SELECT DATETRUNC(month, criado_em) AS mes, SUM(total) AS vendido
FROM pedidos
GROUP BY DATETRUNC(month, criado_em)
ORDER BY mes;
-- 2024-03-01   150.00
-- 2024-04-01   100.00
```

Com dados `(2024-03-02, 100)`, `(2024-03-28, 50)`, `(2024-04-01, 80)` e `(2024-04-15, 20)`, os pedidos de março somam 150 e os de abril somam 100.

## Pedidos do mês de uma data

```sql
SELECT id
FROM pedidos
WHERE criado_em >= DATETRUNC(month, '2024-04-20')
  AND criado_em <  DATEADD(month, 1, DATETRUNC(month, '2024-04-20'));
```

Usar intervalo (`>=` e `<`) em vez de aplicar função na coluna permite ao SQL Server usar o índice de `criado_em`.

## A semana depende do `DATEFIRST`

O início de `week` segue a configuração de primeiro dia da semana:

```sql
SET DATEFIRST 7;  -- domingo
SELECT DATETRUNC(week, CAST('2024-05-15' AS date));  -- 2024-05-12

SET DATEFIRST 1;  -- segunda
SELECT DATETRUNC(week, CAST('2024-05-15' AS date));  -- 2024-05-13
```

Para uma semana sempre iniciada na segunda, use `iso_week`:

```sql
SELECT DATETRUNC(iso_week, CAST('2024-05-15' AS date));  -- 2024-05-13
```

## Cuidados

- Só existe no SQL Server 2022 (compatibilidade 160) ou mais novo.
- Nas versões antigas, o equivalente de mês era `DATEFROMPARTS(YEAR(d), MONTH(d), 1)`.

Executado no SQL Server 2025 (LocalDB). A tabela `pedidos` do relatório foi testada com uma tabela temporária e os quatro pedidos citados.
