---
title: "Ordenar as colunas de um índice composto"
author: "bw3sley"
slug: "order-columns-in-composite-index"
tags:
  - mysql
  - indices
  - performance
created_at: "2022-10-11"

---

# Ordenar as colunas de um índice composto

Um índice composto só ajuda quando a consulta usa as colunas **a partir da primeira, da esquerda para a direita** (a regra do prefixo mais à esquerda). A ordem das colunas na criação do índice importa.

```sql
CREATE INDEX idx_orders_customer_status
  ON orders (customer_id, status);
```

```sql
-- usa o índice: filtra pela primeira coluna
EXPLAIN SELECT * FROM orders WHERE customer_id = 10;

-- usa o índice: filtra pelas duas colunas, na ordem do índice
EXPLAIN SELECT * FROM orders
WHERE customer_id = 10 AND status = 'paid';

-- não aproveita o índice: pula a primeira coluna
EXPLAIN SELECT * FROM orders WHERE status = 'paid';
```

Pense no índice como uma agenda ordenada por sobrenome e depois por nome: dá para achar todos os "Silva" e, dentro deles, um "Ana Silva", mas não dá para buscar só por "Ana" sem olhar a agenda inteira.

Regra prática: coloque primeiro a coluna filtrada com igualdade em quase toda consulta (como `customer_id`), e depois as demais. Confirme sempre com `EXPLAIN`.
