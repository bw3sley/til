---
title: "Verificar existência com EXISTS em subqueries"
author: "bw3sley"
slug: "use-exists-instead-of-in-in-subqueries"
tags:
  - sql
  - subquery
created_at: "2022-12-01"

---

# Verificar existência com EXISTS em subqueries

`EXISTS` retorna verdadeiro quando a subquery encontra pelo menos uma linha. Ele não precisa dos valores retornados, por isso o `SELECT 1` é suficiente.

```sql
CREATE TABLE customers (id INTEGER PRIMARY KEY, name TEXT);
CREATE TABLE orders (id INTEGER PRIMARY KEY, customer_id INTEGER, total INTEGER);

INSERT INTO customers VALUES (1, 'Ana'), (2, 'Bruno'), (3, 'Carla');
INSERT INTO orders VALUES (1, 1, 50), (2, 1, 20), (3, 3, 80);

-- Clientes que têm pelo menos um pedido
SELECT name
FROM customers c
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
-- Ana, Carla

-- Clientes sem nenhum pedido
SELECT name
FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
-- Bruno
```

A diferença para `IN` aparece com `NULL`. Se a subquery retornar algum `NULL`, `NOT IN` não devolve nenhuma linha, enquanto `NOT EXISTS` continua correto.

```sql
INSERT INTO orders VALUES (4, NULL, 10);

SELECT name FROM customers WHERE id NOT IN (SELECT customer_id FROM orders);
-- nenhuma linha

SELECT name
FROM customers c
WHERE NOT EXISTS (SELECT 1 FROM orders o WHERE o.customer_id = c.id);
-- Bruno
```
