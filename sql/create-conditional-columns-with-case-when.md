---
title: "Criar colunas condicionais com `CASE WHEN`"
author: "bw3sley"
slug: "create-conditional-columns-with-case-when"
tags:
  - sql
  - consultas
created_at: "2022-12-01"

---

# Criar colunas condicionais com `CASE WHEN`

`CASE WHEN` devolve um valor diferente conforme uma condição, como um `if / else` dentro da consulta. Serve para classificar linhas, traduzir códigos e criar faixas.

```sql
CREATE TABLE orders (
  id INT PRIMARY KEY,
  customer VARCHAR(50),
  total DECIMAL(10, 2),
  status VARCHAR(20)
);

INSERT INTO orders (id, customer, total, status) VALUES
  (1, 'Ana', 120, 'paid'),
  (2, 'Bruno', 80, 'pending'),
  (3, 'Ana', 300, 'paid'),
  (4, 'Carla', 45, 'canceled'),
  (5, 'Bruno', 220, 'paid');

SELECT
  id,
  total,
  CASE
    WHEN total >= 200 THEN 'alto'
    WHEN total >= 100 THEN 'médio'
    ELSE 'baixo'
  END AS faixa
FROM orders
ORDER BY id;
```

Resultado:

| id | total | faixa |
|---|---|---|
| 1 | 120 | médio |
| 2 | 80 | baixo |
| 3 | 300 | alto |
| 4 | 45 | baixo |
| 5 | 220 | alto |

Também funciona dentro de funções de agregação, para contar por categoria:

```sql
SELECT
  SUM(CASE WHEN status = 'paid' THEN 1 ELSE 0 END) AS pagos,
  SUM(CASE WHEN status = 'pending' THEN 1 ELSE 0 END) AS pendentes
FROM orders;
```

As condições são avaliadas de cima para baixo e vale a primeira que for verdadeira.
