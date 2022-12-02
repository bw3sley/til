---
title: "Organizar consultas com CTE (`WITH`)"
author: "bw3sley"
slug: "organize-queries-with-cte"
tags:
  - sql
  - consultas
  - cte
created_at: "2022-12-02"

---

# Organizar consultas com CTE (`WITH`)

Uma CTE (*Common Table Expression*) dá um nome a uma consulta intermediária, que pode ser usada depois como se fosse uma tabela. Deixa consultas longas mais legíveis que subconsultas aninhadas.

```sql
CREATE TABLE orders (
  id INT PRIMARY KEY,
  customer VARCHAR(50),
  total DECIMAL(10, 2),
  status VARCHAR(20),
  created_at DATE
);

INSERT INTO orders (id, customer, total, status, created_at) VALUES
  (1, 'Ana', 120, 'paid', '2022-11-01'),
  (2, 'Bruno', 80, 'pending', '2022-11-02'),
  (3, 'Ana', 300, 'paid', '2022-11-10'),
  (4, 'Carla', 45, 'canceled', '2022-11-11'),
  (5, 'Bruno', 220, 'paid', '2022-11-15');
```

```sql
WITH paid_orders AS (
  SELECT customer, total
  FROM orders
  WHERE status = 'paid'
),
customer_totals AS (
  SELECT customer, SUM(total) AS total_spent
  FROM paid_orders
  GROUP BY customer
)
SELECT customer, total_spent
FROM customer_totals
WHERE total_spent > 200
ORDER BY total_spent DESC;
```

Resultado com os dados acima:

| customer | total_spent |
|---|---|
| Ana | 420 |
| Bruno | 220 |

Cada bloco resolve uma etapa:

1. `paid_orders` filtra apenas os pedidos pagos.
2. `customer_totals` soma o total por cliente, usando `paid_orders`.
3. A consulta final filtra os clientes que gastaram mais de 200.

Uma CTE pode usar as anteriores, e a definição fica no topo, na ordem em que você pensa no problema. Está disponível no MySQL a partir da versão 8.0.
