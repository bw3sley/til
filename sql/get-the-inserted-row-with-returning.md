---
title: "Obter a linha inserida com RETURNING"
author: "bw3sley"
slug: "get-the-inserted-row-with-returning"
tags:
  - sql
  - dml
created_at: "2022-08-19"

---

# Obter a linha inserida com RETURNING

`RETURNING` devolve as colunas da linha afetada por um `INSERT`, `UPDATE` ou `DELETE`, sem uma segunda consulta para descobrir o id gerado. Existe no PostgreSQL e no SQLite (3.35+).

```sql
CREATE TABLE orders (id INTEGER PRIMARY KEY, customer TEXT, total INTEGER);

INSERT INTO orders (customer, total)
VALUES ('Carla', 99)
RETURNING id, customer;
-- 1  Carla

UPDATE orders SET total = 120 WHERE customer = 'Carla'
RETURNING id, total;
-- 1  120

DELETE FROM orders WHERE id = 1
RETURNING customer;
-- Carla
```

Com `ON CONFLICT DO NOTHING`, a linha ignorada não é retornada. No SQL Server, a cláusula equivalente é `OUTPUT`.
