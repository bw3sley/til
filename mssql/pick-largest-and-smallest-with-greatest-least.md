---
title: "Pegar o maior e o menor valor entre colunas com `GREATEST` e `LEAST`"
author: "bw3sley"
slug: "pick-largest-and-smallest-with-greatest-least"
tags:
  - mssql
  - sql
  - functions
created_at: "2024-08-27"

---

# Pegar o maior e o menor valor entre colunas com `GREATEST` e `LEAST`

`MAX` e `MIN` comparam **linhas** de uma coluna. Para comparar **colunas** da mesma linha, o SQL Server 2022 trouxe `GREATEST` e `LEAST`. Antes disso, era preciso um `CASE` comprido ou um `VALUES` com `MAX`.

## Exemplo

```sql
SELECT GREATEST(3, 9, 5) AS maior,   -- 9
       LEAST(3, 9, 5)    AS menor;   -- 3
```

Um caso real: a última atividade de um cliente entre três datas.

```sql
SELECT cliente_id,
       GREATEST(ultimo_pedido, ultimo_login, ultima_visita) AS ultima_atividade
FROM clientes;
```

## NULL é ignorado

Diferente de `+` ou de `CASE`, os valores `NULL` não contaminam o resultado:

```sql
SELECT GREATEST(10, NULL, 7) AS maior,  -- 10
       LEAST(10, NULL, 7)    AS menor;  -- 7
```

O resultado só é `NULL` se **todos** os argumentos forem `NULL`. Cuidado: se um `NULL` significa "sem dado", talvez você prefira que ele apareça. Nesse caso, trate antes.

## Tipos diferentes

Os argumentos precisam ser comparáveis. `GREATEST(1, 'a')` falha com o erro 245 (conversão de `'a'` para `int`).

## Cuidados

- Existe no SQL Server 2022 (compatibilidade 160) ou mais novo e no Azure SQL.
- O PostgreSQL, o MySQL e o Oracle têm funções com o mesmo nome. Lá, o tratamento de `NULL` pode ser outro, então confira.

Executado no SQL Server 2025 (LocalDB). O exemplo com a tabela `clientes` é ilustrativo e não foi executado.
