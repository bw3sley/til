---
title: "Percorrer hierarquias com CTE recursiva"
author: "bw3sley"
slug: "query-hierarchies-with-recursive-cte"
tags:
  - sql
  - cte
  - recursion
created_at: "2024-05-23"

---

# Percorrer hierarquias com CTE recursiva

Dados em árvore (funcionário e chefe, categoria e subcategoria) ficam em uma única tabela com uma coluna que aponta para o "pai". Uma **CTE recursiva** percorre essa árvore em uma consulta só.

## Dados de exemplo

```sql
-- funcionarios(id, nome, chefe_id)
-- 1 Marta (sem chefe)
-- 2 Paulo -> 1       3 Lia -> 1
-- 4 Davi  -> 2       6 Caio -> 3
-- 5 Rita  -> 4
```

## A consulta

```sql
WITH hierarquia AS (
    -- 1) parte inicial: quem não tem chefe
    SELECT id, nome, chefe_id, 0 AS nivel,
           CAST(nome AS varchar(200)) AS caminho
    FROM funcionarios
    WHERE chefe_id IS NULL

    UNION ALL

    -- 2) parte recursiva: os subordinados de quem já está no resultado
    SELECT f.id, f.nome, f.chefe_id, h.nivel + 1,
           CAST(h.caminho + ' > ' + f.nome AS varchar(200))
    FROM funcionarios AS f
    JOIN hierarquia   AS h ON f.chefe_id = h.id
)
SELECT REPLICATE('  ', nivel) + nome AS organograma, nivel, caminho
FROM hierarquia
ORDER BY caminho;
```

Resultado:

```text
organograma   nivel  caminho
Marta         0      Marta
  Lia         1      Marta > Lia
    Caio      2      Marta > Lia > Caio
  Paulo       1      Marta > Paulo
    Davi      2      Marta > Paulo > Davi
      Rita    3      Marta > Paulo > Davi > Rita
```

## Como funciona

1. A parte antes do `UNION ALL` (âncora) roda uma vez e devolve a raiz.
2. A parte depois (recursiva) roda de novo usando o resultado da rodada anterior, e repete até não surgirem linhas novas.
3. O `nivel` conta a profundidade e o `caminho` acumula os nomes. Ordenar por `caminho` mostra a árvore na ordem certa.

## Gerar números

A recursão também serve para sequências:

```sql
WITH n AS (
    SELECT 1 AS i
    UNION ALL
    SELECT i + 1 FROM n WHERE i < 5
)
SELECT i FROM n;
-- 1, 2, 3, 4, 5
```

## Proteção contra loop infinito

Sem condição de parada, a recursão não termina. O SQL Server interrompe após 100 níveis por padrão:

```sql
WITH n AS (SELECT 1 AS i UNION ALL SELECT i + 1 FROM n)
SELECT COUNT(*) FROM n OPTION (MAXRECURSION 50);
-- Msg 530: The maximum recursion 50 has been exhausted before statement completion.
```

`MAXRECURSION 0` remove o limite, mas só use se tiver certeza de que a recursão termina. Ciclos nos dados (A é chefe de B e B é chefe de A) causam esse erro.

## Sintaxe em outros bancos

No PostgreSQL e no MySQL, escreva `WITH RECURSIVE`. No SQL Server e no Oracle, basta `WITH`.

Executado no SQL Server 2025 (LocalDB).
