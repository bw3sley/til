---
title: "Sincronizar tabelas com `MERGE`, `NOT MATCHED BY SOURCE` e `OUTPUT $action`"
author: "bw3sley"
slug: "sync-tables-with-merge-not-matched-by-source"
tags:
  - mssql
  - sql
  - merge
created_at: "2024-10-03"

---

# Sincronizar tabelas com `MERGE`, `NOT MATCHED BY SOURCE` e `OUTPUT $action`

O `MERGE` básico faz "atualizar se existe, inserir se não existe" (veja o TIL sobre upsert com `MERGE`). Com mais duas cláusulas, ele **sincroniza** uma tabela com outra: também apaga o que sumiu na origem, e o `OUTPUT $action` mostra o que aconteceu.

## Exemplo: conferir o estoque com a contagem física

```sql
CREATE TABLE #estoque (sku VARCHAR(10) PRIMARY KEY, qtd INT);
INSERT #estoque VALUES ('A1', 10), ('B2', 5), ('C3', 7);

CREATE TABLE #contagem (sku VARCHAR(10) PRIMARY KEY, qtd INT);
INSERT #contagem VALUES ('A1', 12), ('B2', 5), ('D4', 3);

MERGE #estoque AS destino
USING #contagem AS origem ON destino.sku = origem.sku
WHEN MATCHED AND destino.qtd <> origem.qtd THEN
  UPDATE SET qtd = origem.qtd
WHEN NOT MATCHED BY TARGET THEN
  INSERT (sku, qtd) VALUES (origem.sku, origem.qtd)
WHEN NOT MATCHED BY SOURCE THEN
  DELETE
OUTPUT $action AS acao,
       COALESCE(inserted.sku, deleted.sku) AS sku,
       deleted.qtd AS antes,
       inserted.qtd AS depois;
```

Resultado:

| acao   | sku | antes | depois |
|--------|-----|-------|--------|
| UPDATE | A1  | 10    | 12     |
| DELETE | C3  | 7     | NULL   |
| INSERT | D4  | NULL  | 3      |

A tabela `#estoque` fica com `A1 = 12`, `B2 = 5` e `D4 = 3`.

## As três situações

- `WHEN MATCHED`: a chave existe nas duas tabelas. O `AND destino.qtd <> origem.qtd` evita atualizar linhas iguais (o `B2` não aparece no resultado).
- `WHEN NOT MATCHED BY TARGET` (o padrão de `WHEN NOT MATCHED`): existe só na origem, então insere (`D4`).
- `WHEN NOT MATCHED BY SOURCE`: existe só no destino, então atualiza ou apaga (`C3`).

## `OUTPUT $action`

`$action` retorna `INSERT`, `UPDATE` ou `DELETE` para cada linha afetada. `inserted` guarda os valores novos e `deleted` os antigos. Como um dos lados é `NULL` em inserção e exclusão, o `COALESCE` junta a chave.

## Cuidados

- O `NOT MATCHED BY SOURCE ... DELETE` apaga **tudo** que não está na origem. Se a origem vier incompleta (um carregamento que falhou), você perde dados. Teste antes com um `SELECT` ou dentro de uma transação.
- A cláusula `ON` deve usar uma chave que seja única na origem, caso contrário o `MERGE` falha com erro de várias linhas casando com o mesmo destino.
- O `MERGE` do SQL Server tem histórico de bugs. Muitos times preferem `UPDATE` e `INSERT` separados dentro de uma transação. Para ações em lote, vale testar com carga real.

Executado no SQL Server 2025 (LocalDB). A ordem das linhas do `OUTPUT` não é garantida.
