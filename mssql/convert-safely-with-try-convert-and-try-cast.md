---
title: "Converter valores sem erro com `TRY_CONVERT` e `TRY_CAST`"
author: "bw3sley"
slug: "convert-safely-with-try-convert-and-try-cast"
tags:
  - mssql
  - sql-server
  - conversion
created_at: "2023-04-03"

---

# Converter valores sem erro com `TRY_CONVERT` e `TRY_CAST`

`CONVERT` e `CAST` interrompem a consulta inteira quando um valor não converte. `TRY_CONVERT` e `TRY_CAST` devolvem `NULL` no lugar do erro.

## O problema

```sql
SELECT CONVERT(int, '12a');
-- Msg 245: Conversion failed when converting the varchar value '12a' to data type int.
```

Numa importação com milhares de linhas, uma linha ruim derruba tudo.

## Com `TRY_CONVERT`

```sql
CREATE TABLE #importacao (id int, total_texto varchar(20), data_texto varchar(20));
INSERT #importacao VALUES
  (1, '120.50', '2023-04-03'),
  (2, 'abc',    '2023-04-04'),
  (3, '80',     '2023-02-30'),
  (4, '',       '2023-04-05');

SELECT id,
       total_texto,
       TRY_CONVERT(decimal(10,2), total_texto) AS total,
       TRY_CONVERT(date, data_texto)           AS data
FROM #importacao;
```

```text
id total_texto total  data
1  120.50      120.50 2023-04-03
2  abc         NULL   2023-04-04
3  80          80.00  NULL
4              NULL   2023-04-05
```

Repare que `2023-02-30` não existe e virou `NULL`, sem erro.

## Achar as linhas com problema

```sql
SELECT id, total_texto
FROM #importacao
WHERE TRY_CONVERT(decimal(10,2), total_texto) IS NULL;
-- 2  abc
-- 4  (vazio)
```

Se o valor original também pode ser `NULL`, essa consulta traz esses casos junto. Filtre `total_texto IS NOT NULL` se precisar separar.

## Trocar `NULL` por um padrão

```sql
SELECT id, ISNULL(TRY_CONVERT(decimal(10,2), total_texto), 0) AS total_ou_zero
FROM #importacao;
```

## `TRY_CAST` é a versão do `CAST`

```sql
SELECT TRY_CAST('2023-04-03' AS date);  -- 2023-04-03
SELECT TRY_CAST(' 7 ' AS int);          -- 7 (espaços nas pontas são aceitos)
SELECT TRY_CONVERT(int, '1e3');         -- NULL (notação científica não vira int)
SELECT TRY_CONVERT(float, '1e3');       -- 1000
```

Use `TRY_CONVERT` quando precisar de um `style` (formato de data, por exemplo); `TRY_CAST` quando basta o tipo.

Executado no SQL Server 2025 (LocalDB). Essas funções existem desde o SQL Server 2012.
