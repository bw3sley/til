---
title: "Inserir ou atualizar com ON CONFLICT"
author: "bw3sley"
slug: "insert-or-update-with-on-conflict"
tags:
  - sql
  - upsert
created_at: "2022-08-17"

---

# Inserir ou atualizar com ON CONFLICT

Um upsert insere a linha e, se a chave já existir, atualiza em vez de gerar erro. No PostgreSQL e no SQLite, usa-se `ON CONFLICT`.

```sql
CREATE TABLE stock (sku TEXT PRIMARY KEY, qty INTEGER);
INSERT INTO stock VALUES ('A', 10);

-- Existe: soma ao que já tinha
INSERT INTO stock VALUES ('A', 5)
ON CONFLICT (sku) DO UPDATE SET qty = qty + excluded.qty;

-- Não existe: insere
INSERT INTO stock VALUES ('B', 3)
ON CONFLICT (sku) DO UPDATE SET qty = qty + excluded.qty;

SELECT * FROM stock ORDER BY sku;
-- A  15
-- B  3
```

`excluded` representa a linha que tentou entrar. Para ignorar duplicatas sem atualizar:

```sql
INSERT INTO stock VALUES ('A', 1) ON CONFLICT (sku) DO NOTHING;
```

No MySQL, o equivalente é `INSERT ... ON DUPLICATE KEY UPDATE`, e no SQL Server, `MERGE`.
