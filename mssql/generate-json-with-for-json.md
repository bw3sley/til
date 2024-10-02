---
title: "Gerar JSON a partir de consultas com `FOR JSON`"
author: "bw3sley"
slug: "generate-json-with-for-json"
tags:
  - mssql
  - sql
  - json
created_at: "2024-10-01"

---

# Gerar JSON a partir de consultas com `FOR JSON`

A cláusula `FOR JSON` faz o contrário do `OPENJSON`: transforma o resultado de um `SELECT` em um texto JSON, pronto para uma API.

## Exemplo

```sql
CREATE TABLE #pedidos (id INT, cliente VARCHAR(20), total DECIMAL(10,2), obs VARCHAR(20) NULL);
INSERT #pedidos VALUES (1, 'Ana', 120.5, NULL), (2, 'Bruno', 80, 'urgente');

SELECT id, cliente, total, obs FROM #pedidos FOR JSON PATH;
```

```json
[{"id":1,"cliente":"Ana","total":120.50},{"id":2,"cliente":"Bruno","total":80.00,"obs":"urgente"}]
```

Repare que a coluna `obs` **sumiu** no primeiro pedido: valores `NULL` são omitidos por padrão.

## Opções

```sql
-- manter os nulos
SELECT id, cliente, total, obs FROM #pedidos FOR JSON PATH, INCLUDE_NULL_VALUES;
-- [{"id":1,"cliente":"Ana","total":120.50,"obs":null}, ...]

-- embrulhar em um objeto raiz
SELECT id, cliente FROM #pedidos FOR JSON PATH, ROOT('pedidos');
-- {"pedidos":[{"id":1,"cliente":"Ana"},{"id":2,"cliente":"Bruno"}]}

-- uma linha só, sem o array
SELECT TOP 1 id, cliente FROM #pedidos FOR JSON PATH, WITHOUT_ARRAY_WRAPPER;
-- {"id":1,"cliente":"Ana"}
```

## Objetos aninhados com `PATH`

Um ponto no alias cria um objeto dentro do outro:

```sql
SELECT id AS 'pedido.id', cliente AS 'pedido.cliente' FROM #pedidos FOR JSON PATH, ROOT('pedidos');
-- {"pedidos":[{"pedido":{"id":1,"cliente":"Ana"}}, ...]}
```

## Arrays dentro de objetos: subconsulta

```sql
SELECT c.cliente,
       (SELECT p.id, p.total FROM #pedidos p WHERE p.cliente = c.cliente FOR JSON PATH) AS pedidos
FROM (SELECT DISTINCT cliente FROM #pedidos) c
FOR JSON PATH;
-- [{"cliente":"Ana","pedidos":[{"id":1,"total":120.50}]}, {"cliente":"Bruno","pedidos":[{"id":2,"total":80.00}]}]
```

O resultado da subconsulta com `FOR JSON` entra como JSON de verdade, e não como um texto escapado.

## `PATH` ou `AUTO`?

`FOR JSON AUTO` monta a estrutura sozinho, pela ordem das tabelas do `JOIN`. `PATH` dá controle total sobre o formato, e é o que costuma ser preferido.

## Cuidados

- O resultado chega como texto, e o SQL Server pode quebrá-lo em várias linhas para resultados grandes. Para ler no código, concatene todas as linhas retornadas.
- Valores `DECIMAL` saem como número (`120.50`), mantendo as casas decimais.
- Exige o SQL Server 2016 ou mais novo.

Executado no SQL Server 2025 (LocalDB).
