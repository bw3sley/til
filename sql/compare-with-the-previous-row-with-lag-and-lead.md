---
title: "Comparar com a linha anterior e a próxima com LAG() e LEAD()"
author: "bw3sley"
slug: "compare-with-the-previous-row-with-lag-and-lead"
tags:
  - sql
  - window-functions
created_at: "2022-07-20"

---

# Comparar com a linha anterior e a próxima com LAG() e LEAD()

`LAG` traz o valor da linha anterior e `LEAD` o da próxima, dentro de uma janela ordenada, sem fazer self join.

```sql
CREATE TABLE orders (id INTEGER PRIMARY KEY, customer TEXT, total INTEGER, day TEXT);

INSERT INTO orders VALUES
  (1, 'Ana', 50, '2022-12-01'),
  (2, 'Ana', 80, '2022-12-05'),
  (3, 'Bruno', 30, '2022-12-02'),
  (4, 'Ana', 20, '2022-12-09');

SELECT customer, day, total,
       LAG(total)  OVER (PARTITION BY customer ORDER BY day) AS previous,
       LEAD(total) OVER (PARTITION BY customer ORDER BY day) AS next,
       total - LAG(total) OVER (PARTITION BY customer ORDER BY day) AS difference
FROM orders
ORDER BY customer, day;
```

| customer | day | total | previous | next | difference |
|---|---|---|---|---|---|
| Ana | 2022-12-01 | 50 | NULL | 80 | NULL |
| Ana | 2022-12-05 | 80 | 50 | 20 | 30 |
| Ana | 2022-12-09 | 20 | 80 | NULL | -60 |
| Bruno | 2022-12-02 | 30 | NULL | NULL | NULL |

`PARTITION BY` reinicia a janela por cliente, então a primeira compra de cada um não tem anterior (`NULL`). Um segundo argumento define o salto e um terceiro, o valor padrão: `LAG(total, 1, 0)`.
