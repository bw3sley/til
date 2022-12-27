---
title: "Paginar resultados com LIMIT e OFFSET"
author: "bw3sley"
slug: "paginate-results-with-limit-and-offset"
tags:
  - sql
  - pagination
created_at: "2022-12-27"

---

# Paginar resultados com LIMIT e OFFSET

`LIMIT` define quantas linhas voltam e `OFFSET` define quantas linhas pular. Juntos, formam a base da paginação.

```sql
CREATE TABLE orders (id INTEGER PRIMARY KEY, total INTEGER);
INSERT INTO orders VALUES (1, 50), (2, 20), (3, 80);

-- Página 1 (2 itens por página)
SELECT id, total FROM orders ORDER BY id LIMIT 2 OFFSET 0;
-- (1, 50), (2, 20)

-- Página 2
SELECT id, total FROM orders ORDER BY id LIMIT 2 OFFSET 2;
-- (3, 80)
```

O deslocamento de uma página é `(página - 1) * itens_por_página`. Sempre use `ORDER BY`, senão a ordem não é garantida e as páginas podem repetir ou perder itens.

Em tabelas muito grandes, `OFFSET` fica lento porque o banco ainda lê as linhas puladas. Nesses casos, filtrar pelo último id visto costuma ser mais eficiente:

```sql
SELECT id, total FROM orders WHERE id > 2 ORDER BY id LIMIT 2;
```

No SQL Server, o equivalente é `OFFSET 2 ROWS FETCH NEXT 2 ROWS ONLY`, usado após o `ORDER BY`.
