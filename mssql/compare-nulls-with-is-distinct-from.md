---
title: "Comparar valores que podem ser `NULL` com `IS DISTINCT FROM`"
author: "bw3sley"
slug: "compare-nulls-with-is-distinct-from"
tags:
  - mssql
  - sql-server
  - null
created_at: "2024-07-30"

---

# Comparar valores que podem ser `NULL` com `IS DISTINCT FROM`

No SQL, `NULL` não é igual a nada, nem a outro `NULL`. Comparar colunas que aceitam `NULL` com `=` ou `<>` esconde diferenças. O `IS DISTINCT FROM` (SQL Server 2022) trata `NULL` como um valor comum.

## O problema

Duas versões do cadastro de telefones, uma antiga e outra nova:

```sql
-- a:  1 '111' | 2 NULL | 3 '333' | 4 NULL
-- b:  1 '111' | 2 NULL | 3 '999' | 4 '444'
```

Quais telefones mudaram?

```sql
SELECT a.id, a.tel, b.tel AS tel_b
FROM a JOIN b ON a.id = b.id
WHERE a.tel <> b.tel;
```

```text
id  tel  tel_b
3   333  999
```

O `id` 4 mudou (de `NULL` para `'444'`), mas **não aparece**. Qualquer comparação com `NULL` resulta em "desconhecido", e o `WHERE` descarta essas linhas.

## Com `IS DISTINCT FROM`

```sql
SELECT a.id, a.tel, b.tel AS tel_b
FROM a JOIN b ON a.id = b.id
WHERE a.tel IS DISTINCT FROM b.tel;
```

```text
id  tel   tel_b
3   333   999
4   NULL  444
```

Os dois `NULL` do `id` 2 são tratados como **iguais** (sem mudança), e a troca de `NULL` para `'444'` aparece.

## O contrário: `IS NOT DISTINCT FROM`

```sql
SELECT a.id
FROM a JOIN b ON a.id = b.id
WHERE a.tel IS NOT DISTINCT FROM b.tel;
-- 1, 2
```

Os ids `1` (`'111'` nos dois) e `2` (`NULL` nos dois) são considerados iguais.

## Comparação direta

```sql
SELECT
  CASE WHEN NULL = NULL THEN 'igual' ELSE 'nao' END                   AS comum,   -- nao
  CASE WHEN NULL IS NOT DISTINCT FROM NULL THEN 'igual' ELSE 'nao' END AS novo;   -- igual
```

`1 IS DISTINCT FROM NULL` é verdadeiro. Nunca é "desconhecido".

## O jeito antigo

Antes, era preciso escrever uma comparação longa para cobrir os três casos:

```sql
WHERE a.tel <> b.tel
   OR (a.tel IS NULL AND b.tel IS NOT NULL)
   OR (a.tel IS NOT NULL AND b.tel IS NULL)
```

## Uso em `MERGE` e em JOIN

Em um `MERGE` que atualiza só quando algo mudou, o `IS DISTINCT FROM` evita `UPDATE` desnecessário:

```sql
WHEN MATCHED AND destino.tel IS DISTINCT FROM origem.tel THEN
    UPDATE SET tel = origem.tel
```

Também serve na condição de `JOIN` para casar `NULL` com `NULL`.

## Cuidados

- Só existe no SQL Server 2022 (compatibilidade 160) ou mais novo. No PostgreSQL, a sintaxe é a mesma.
- Em colunas indexadas, esse operador pode não usar o índice tão bem quanto o `=`. Meça se a tabela for grande.

Executado no SQL Server 2025 (LocalDB), com tabelas temporárias. O trecho com `MERGE` é ilustrativo e não foi executado.
