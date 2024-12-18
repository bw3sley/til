---
title: "Dividir linhas em grupos iguais com `NTILE`"
author: "bw3sley"
slug: "split-rows-into-equal-groups-with-ntile"
tags:
  - sql
  - window-functions
  - ntile
created_at: "2024-12-18"

---

# Dividir linhas em grupos iguais com `NTILE`

A função `NTILE(n)` divide as linhas ordenadas em `n` grupos do mesmo tamanho e diz a qual grupo cada linha pertence. Serve para quartis, decis e para classificar clientes em faixas.

## Exemplo: quartis de clientes por valor gasto

```sql
SELECT cliente,
       total,
       NTILE(4) OVER (ORDER BY total DESC) AS quartil
FROM compras;
```

| cliente | total | quartil |
|---|---|---|
| A | 500 | 1 |
| B | 400 | 1 |
| C | 300 | 2 |
| D | 200 | 2 |
| E | 100 | 3 |
| F | 50 | 3 |
| G | 10 | 4 |

O quartil 1 são os clientes que mais gastaram.

## E quando não divide certo?

São 7 clientes em 4 grupos: 7 não é múltiplo de 4. As linhas que sobram vão para os **primeiros** grupos, então os grupos 1, 2 e 3 ficam com 2 linhas e o 4 com 1. Com `NTILE(3)`: 3, 2 e 2 linhas.

## Por faixa dentro de um grupo

```sql
NTILE(3) OVER (PARTITION BY regiao ORDER BY total DESC)
```

Cada região é dividida em 3 faixas separadamente.

## `NTILE` não é percentil

Ele divide pela **quantidade** de linhas, não pelo valor. Se muitos clientes tiverem o mesmo total, linhas empatadas podem cair em grupos diferentes. Para ranking com empate, use `RANK` ou `PERCENT_RANK`.

## Onde existe

SQL Server, PostgreSQL, MySQL 8 e SQLite 3.25+.

## Teste

Executado no SQL Server 2025 (LocalDB): `NTILE(4)` e `NTILE(3)` sobre 7 clientes, com a distribuição acima. O `PARTITION BY` e a disponibilidade nos outros bancos seguem a documentação e não foram executados.
