---
title: "Obter as linhas afetadas com OUTPUT"
author: "bw3sley"
slug: "get-affected-rows-with-output"
tags:
  - mssql
  - dml
created_at: "2022-08-24"

---

# Obter as linhas afetadas com OUTPUT

No SQL Server, `OUTPUT` devolve as linhas afetadas por `INSERT`, `UPDATE`, `DELETE` ou `MERGE`. Os pseudo-registros `inserted` e `deleted` dão acesso aos valores novos e antigos.

```sql
INSERT INTO orders (customer, total)
OUTPUT inserted.id, inserted.customer
VALUES ('Carla', 99);

UPDATE orders
SET total = 120
OUTPUT deleted.total AS old_total, inserted.total AS new_total
WHERE customer = 'Carla';

DELETE FROM orders
OUTPUT deleted.id, deleted.customer
WHERE id = 1;
```

No `UPDATE`, `deleted` tem os valores antes e `inserted` os valores depois. Para guardar o resultado, use `OUTPUT ... INTO @tabela`. Este exemplo é para SQL Server e não foi executado aqui.
