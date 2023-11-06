---
title: "Ranquear linhas com `RANK`, `DENSE_RANK` e `ROW_NUMBER`"
author: "bw3sley"
slug: "rank-rows-with-rank-dense-rank-and-row-number"
tags:
  - sql
  - window-functions
  - ranking
created_at: "2023-11-06"

---

# Ranquear linhas com `RANK`, `DENSE_RANK` e `ROW_NUMBER`

As três funções numeram linhas por uma ordem. A diferença está no que acontece quando há **empate**.

## Dados: vendas por vendedor

```sql
CREATE TABLE vendas (vendedor varchar(10), total int);
INSERT INTO vendas VALUES
  ('Ana', 500), ('Bruno', 500), ('Carla', 300), ('Diego', 200), ('Eva', 200);
```

## As três lado a lado

```sql
SELECT vendedor, total,
       ROW_NUMBER() OVER (ORDER BY total DESC, vendedor) AS rn,
       RANK()       OVER (ORDER BY total DESC)           AS rk,
       DENSE_RANK() OVER (ORDER BY total DESC)           AS dr
FROM vendas
ORDER BY total DESC, vendedor;
```

```text
vendedor  total  rn  rk  dr
Ana       500    1   1   1
Bruno     500    2   1   1
Carla     300    3   3   2
Diego     200    4   4   3
Eva       200    5   4   3
```

| Função | Empate | Depois do empate |
|---|---|---|
| `ROW_NUMBER` | desempata de forma arbitrária (ou pelo critério extra) | continua 1, 2, 3… |
| `RANK` | mesmo número | **pula** posições (1, 1, 3) |
| `DENSE_RANK` | mesmo número | **não pula** (1, 1, 2) |

Para o `ROW_NUMBER` ser previsível, coloque um critério de desempate no `ORDER BY` (como `vendedor`, acima).

## Top 2 posições (com empate)

Filtrar o resultado de uma função de janela exige uma subconsulta ou CTE:

```sql
WITH ranking AS (
  SELECT vendedor, total,
         DENSE_RANK() OVER (ORDER BY total DESC) AS dr
  FROM vendas
)
SELECT vendedor, total FROM ranking WHERE dr <= 2;
-- Ana 500, Bruno 500, Carla 300
```

Com `DENSE_RANK`, "as duas maiores posições" trazem 3 pessoas, porque Ana e Bruno empatam.

## Reiniciar a contagem por grupo

```sql
SELECT regiao, vendedor, total,
       RANK() OVER (PARTITION BY regiao ORDER BY total DESC) AS posicao
FROM vendas_regiao;
```

```text
Norte  Carla  400  1
Norte  Diego  400  1
Norte  Eva    100  3
Sul    Ana    500  1
Sul    Bruno  300  2
```

Executado no SQL Server 2025 (LocalDB) e no SQLite. A sintaxe é a mesma nos dois.
