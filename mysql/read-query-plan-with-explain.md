---
title: "Ver o plano de uma consulta com `EXPLAIN`"
author: "bw3sley"
slug: "read-query-plan-with-explain"
tags:
  - mysql
  - performance
  - indices
created_at: "2022-10-10"

---

# Ver o plano de uma consulta com `EXPLAIN`

`EXPLAIN` mostra **como o MySQL pretende executar** uma consulta: se usa um índice e quantas linhas precisa examinar. É o primeiro passo para descobrir por que uma consulta está lenta.

```sql
CREATE TABLE orders (
  id INT AUTO_INCREMENT PRIMARY KEY,
  customer_id INT NOT NULL,
  total DECIMAL(10, 2) NOT NULL
);

-- sem índice em customer_id
EXPLAIN SELECT * FROM orders WHERE customer_id = 10;
```

As colunas mais úteis do resultado (valores ilustrativos):

| Coluna | Antes do índice | Depois do índice |
|---|---|---|
| `type` | `ALL` (lê a tabela inteira) | `ref` (usa o índice) |
| `key` | `NULL` | `idx_orders_customer_id` |
| `rows` | número próximo do total da tabela | poucas linhas |

```sql
CREATE INDEX idx_orders_customer_id ON orders (customer_id);

EXPLAIN SELECT * FROM orders WHERE customer_id = 10;
```

- **`type = ALL`** indica varredura completa da tabela.
- **`key`** mostra o índice escolhido; `NULL` significa que nenhum foi usado.
- **`rows`** é uma estimativa de quantas linhas serão lidas.

Rode o `EXPLAIN` antes e depois de criar um índice para ter certeza de que ele foi usado.
