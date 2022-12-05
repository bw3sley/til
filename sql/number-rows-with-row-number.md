---
title: "Numerar linhas com `ROW_NUMBER()`"
author: "bw3sley"
slug: "number-rows-with-row-number"
tags:
  - sql
  - window-functions
created_at: "2022-12-05"

---

# Numerar linhas com `ROW_NUMBER()`

Window functions calculam um valor para cada linha olhando para um grupo de linhas relacionadas, **sem juntar o resultado** como o `GROUP BY` faz. `ROW_NUMBER()` numera as linhas dentro de cada grupo.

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
SELECT
  customer,
  id,
  created_at,
  ROW_NUMBER() OVER (
    PARTITION BY customer
    ORDER BY created_at DESC
  ) AS position
FROM orders
ORDER BY customer, position;
```

Resultado com os dados acima:

| customer | id | created_at | position |
|---|---|---|---|
| Ana | 3 | 2022-11-10 | 1 |
| Ana | 1 | 2022-11-01 | 2 |
| Bruno | 5 | 2022-11-15 | 1 |
| Bruno | 2 | 2022-11-02 | 2 |
| Carla | 4 | 2022-11-11 | 1 |

- **`PARTITION BY customer`:** reinicia a numeração para cada cliente.
- **`ORDER BY created_at DESC`:** o pedido mais recente recebe o número 1.

Para obter só o pedido mais recente de cada cliente, filtre pela posição em uma subconsulta:

```sql
SELECT customer, id
FROM (
  SELECT
    customer,
    id,
    ROW_NUMBER() OVER (PARTITION BY customer ORDER BY created_at DESC) AS position
  FROM orders
) AS ranked
WHERE position = 1
ORDER BY customer;
```

Resultado: `Ana` com o pedido 3, `Bruno` com o 5 e `Carla` com o 4. Disponível no MySQL 8.0 e posteriores.
