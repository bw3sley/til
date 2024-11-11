---
title: "Numerar os itens de `STRING_SPLIT` com `ordinal`"
author: "bw3sley"
slug: "number-split-values-with-string-split-ordinal"
tags:
  - mssql
  - string-split
  - t-sql
created_at: "2024-11-11"

---

# Numerar os itens de `STRING_SPLIT` com `ordinal`

Desde o SQL Server 2022, a `STRING_SPLIT` aceita um terceiro argumento, `enable_ordinal`. Com `1`, ela devolve uma coluna `ordinal` com a posição de cada item, algo que a versão antiga não garantia.

## Exemplo

```sql
SELECT value, ordinal
FROM STRING_SPLIT('A1,B2,C3', ',', 1);
```

| value | ordinal |
|---|---|
| A1 | 1 |
| B2 | 2 |
| C3 | 3 |

Sem o `1`, a documentação avisa que a ordem das linhas **não é garantida**.

## Uma lista por linha com `CROSS APPLY`

```sql
CREATE TABLE #pedidos (id INT, skus VARCHAR(50));
INSERT #pedidos VALUES (1, 'A1,B2'), (2, 'C3');

SELECT p.id, s.ordinal, s.value AS sku
FROM #pedidos p
CROSS APPLY STRING_SPLIT(p.skus, ',', 1) s
ORDER BY p.id, s.ordinal;
```

| id | ordinal | sku |
|---|---|---|
| 1 | 1 | A1 |
| 1 | 2 | B2 |
| 2 | 1 | C3 |

## Cuidados

- Itens vazios **não somem**: `'A1,B2,,C3'` devolve uma linha com `value` vazio.
- Espaços ao redor ficam no valor. Use `TRIM(value)`.
- Só existe a partir do SQL Server 2022 (nível de compatibilidade 130 ou mais) e no Azure SQL.
- Se puder, guarde os itens em uma tabela própria, em vez de uma lista separada por vírgulas.

## Teste

Executado no SQL Server 2025 (LocalDB): a lista simples, o item vazio e o `CROSS APPLY` com as colunas `value` e `ordinal`.
