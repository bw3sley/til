---
title: "Agrupar datas em janelas fixas com `DATE_BUCKET`"
author: "bw3sley"
slug: "group-dates-into-fixed-windows-with-date-bucket"
tags:
  - mssql
  - t-sql
  - datas
created_at: "2024-12-06"

---

# Agrupar datas em janelas fixas com `DATE_BUCKET`

A função `DATE_BUCKET` (SQL Server 2022) devolve o início da janela de tempo em que uma data cai, com o tamanho que você escolher. É o que faltava para agrupar vendas "a cada 15 minutos".

## Exemplo

```sql
SELECT DATE_BUCKET(MINUTE, 15, '2024-12-06 10:37:12');
-- 2024-12-06 10:30:00.000
```

Os argumentos são a parte da data (`MINUTE`, `HOUR`, `DAY`, `WEEK`...), o tamanho da janela e a data.

## Vendas por janela de 15 minutos

```sql
CREATE TABLE #vendas (feita_em DATETIME2, valor DECIMAL(10,2));
INSERT #vendas VALUES
  ('2024-12-06 10:02', 10), ('2024-12-06 10:14', 20),
  ('2024-12-06 10:20', 5),  ('2024-12-06 10:37', 7);

SELECT DATE_BUCKET(MINUTE, 15, feita_em) AS janela,
       COUNT(*)   AS vendas,
       SUM(valor) AS total
FROM #vendas
GROUP BY DATE_BUCKET(MINUTE, 15, feita_em)
ORDER BY janela;
```

| janela | vendas | total |
|---|---|---|
| 10:00 | 2 | 30.00 |
| 10:15 | 1 | 5.00 |
| 10:30 | 1 | 7.00 |

## Semanas

```sql
SELECT DATE_BUCKET(WEEK, 2, '2024-12-06');
-- 2024-12-02
```

Janelas de 2 semanas, contadas a partir da origem padrão.

## A origem

A origem padrão é `1900-01-01`, uma **segunda-feira**. Por isso as semanas começam na segunda. Há um quarto argumento para definir outra origem, caso as janelas precisem começar em outro dia.

## Diferença para `DATETRUNC`

O `DATETRUNC(MINUTE, x)` corta em 1 minuto, 1 hora, 1 dia. O `DATE_BUCKET` aceita um tamanho qualquer (15 minutos, 2 semanas).

## Teste

Executado no SQL Server 2025 (LocalDB): as janelas de 15 minutos com a soma por janela e o exemplo com `WEEK`. O quarto argumento (origem) não foi executado.
