---
title: "Escolher entre DISTINCT, GROUP BY e EXISTS"
author: "bw3sley"
slug: "choose-between-distinct-group-by-and-exists"
tags:
  - mssql
  - sql
created_at: "2022-08-31"

---

# Escolher entre DISTINCT, GROUP BY e EXISTS

Os três eliminam repetições, mas servem a objetivos diferentes.

```sql
-- Valores únicos
SELECT DISTINCT customer_id FROM orders;

-- Valores únicos + cálculo por grupo
SELECT customer_id, COUNT(*) AS orders, SUM(total) AS total
FROM orders
GROUP BY customer_id;

-- Só saber se existe pelo menos uma linha relacionada
SELECT c.name
FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
```

- **`DISTINCT`:** quando só precisa da lista sem repetição.
- **`GROUP BY`:** quando precisa de contagem, soma ou média por grupo.
- **`EXISTS`:** quando só importa se há ou não linhas relacionadas.

Um `JOIN` entre clientes e pedidos repete o cliente a cada pedido, e `DISTINCT` apenas esconde essa repetição. Com `EXISTS`, o cliente aparece uma vez, o SQL Server pode parar na primeira linha encontrada, e `NOT EXISTS` lida bem com `NULL`. Este exemplo é para SQL Server e não foi executado aqui; a lógica foi conferida em SQLite.
