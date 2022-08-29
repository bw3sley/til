---
title: "Inserir ou atualizar com MERGE"
author: "bw3sley"
slug: "upsert-with-merge"
tags:
  - mssql
  - upsert
created_at: "2022-08-29"

---

# Inserir ou atualizar com MERGE

`MERGE` compara uma origem com um destino e decide, linha a linha, se insere, atualiza ou remove.

```sql
MERGE stock AS target
USING (VALUES ('A', 5), ('B', 3)) AS source (sku, qty)
    ON target.sku = source.sku
WHEN MATCHED THEN
    UPDATE SET target.qty = target.qty + source.qty
WHEN NOT MATCHED BY TARGET THEN
    INSERT (sku, qty) VALUES (source.sku, source.qty);
```

Se `A` já existe, a quantidade é somada. Se `B` não existe, é inserida. O `MERGE` precisa terminar com `;`.

Há também `WHEN NOT MATCHED BY SOURCE`, que atua em linhas que existem só no destino (por exemplo, para removê-las). Em ambientes concorrentes, use `HOLDLOCK` para evitar condições de corrida. Este exemplo é para SQL Server e não foi executado aqui.
