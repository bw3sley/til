---
title: "Calcular datas com `DATEADD`, `DATEDIFF` e `EOMONTH`"
author: "bw3sley"
slug: "calculate-dates-with-dateadd-datediff-and-eomonth"
tags:
  - mssql
  - sql-server
  - dates
created_at: "2023-11-20"

---

# Calcular datas com `DATEADD`, `DATEDIFF` e `EOMONTH`

Três funções resolvem a maior parte das contas com datas no SQL Server: somar, medir diferença e achar o fim do mês.

## Dados

```sql
CREATE TABLE #pedidos (id int, cliente varchar(10), criado_em date, prazo date, pago bit);
INSERT #pedidos VALUES
  (1, 'Ana',   '2023-10-05', '2023-10-12', 1),
  (2, 'Bruno', '2023-10-28', '2023-11-04', 0),
  (3, 'Carla', '2023-11-02', '2023-11-09', 1),
  (4, 'Ana',   '2023-11-20', '2023-11-25', 0),
  (5, 'Diego', '2023-11-30', '2023-12-07', 0);

DECLARE @hoje date = '2023-11-27';
```

## `DATEADD`: somar ou subtrair

```sql
SELECT DATEADD(day, 7, @hoje);                -- 2023-12-04
SELECT DATEADD(month, -1, @hoje);             -- 2023-10-27
SELECT DATEADD(month, 1, '2023-01-31');       -- 2023-02-28 (ajusta para o último dia)
```

## `DATEDIFF`: diferença entre duas datas

```sql
SELECT DATEDIFF(day, '2023-11-20', @hoje);          -- 7
SELECT DATEDIFF(month, '2023-10-31', '2023-11-01'); -- 1 (!)
SELECT DATEDIFF(year, '2023-12-31', '2024-01-01');  -- 1 (!)
```

Atenção: `DATEDIFF` conta **fronteiras cruzadas**, não tempo decorrido. De 31/10 para 01/11 passou um dia, mas virou o mês, então retorna 1.

## `EOMONTH`: fim do mês

```sql
SELECT EOMONTH(@hoje);       -- 2023-11-30
SELECT EOMONTH(@hoje, -1);   -- 2023-10-31 (fim do mês passado)
SELECT DATEADD(day, 1, EOMONTH(@hoje, -1)); -- 2023-11-01 (início do mês)
```

O segundo argumento move meses para a frente ou para trás. Somando 1 dia ao fim do mês anterior, você tem o início do mês atual.

## Pedidos do mês atual

```sql
SELECT id, cliente, criado_em
FROM #pedidos
WHERE criado_em >= DATEADD(day, 1, EOMONTH(@hoje, -1))
  AND criado_em <= EOMONTH(@hoje)
ORDER BY id;
-- 3 Carla 2023-11-02
-- 4 Ana   2023-11-20
-- 5 Diego 2023-11-30
```

Em colunas `datetime`, prefira `< DATEADD(day, 1, EOMONTH(...))`, porque `<= EOMONTH` perde os horários do último dia.

## Pedidos em atraso

```sql
SELECT id, cliente, prazo, DATEDIFF(day, prazo, @hoje) AS dias_atraso
FROM #pedidos
WHERE pago = 0 AND prazo < @hoje
ORDER BY id;
-- 2 Bruno 2023-11-04 23
-- 4 Ana   2023-11-25 2
```

Executado no SQL Server 2025 (LocalDB).
