---
title: "Cruzar dados em tabela com `pivot_table` no pandas"
author: "bw3sley"
slug: "summarize-with-pivot-table"
tags:
  - python
  - pandas
  - reports
created_at: "2024-07-11"

---

# Cruzar dados em tabela com `pivot_table` no pandas

`pivot_table` cria uma tabela cruzada: valores de uma coluna viram linhas, valores de outra viram colunas, e o cruzamento é resumido por uma função. É a tabela dinâmica do Excel.

## Dados de exemplo

```python
import pandas as pd

df = pd.DataFrame({
    "vendedor":  ["Ana", "Ana", "Ana", "Bruno", "Bruno", "Carla"],
    "mes":       ["jan", "fev", "fev", "jan", "mar", "jan"],
    "categoria": ["bebidas", "bebidas", "snacks", "snacks", "bebidas", "bebidas"],
    "total":     [100, 150, 50, 80, 60, 40],
})
```

## Vendedor por mês

```python
df.pivot_table(index="vendedor", columns="mes", values="total", aggfunc="sum")
# mes         fev    jan   mar
# vendedor
# Ana       200.0  100.0   NaN
# Bruno       NaN   80.0  60.0
# Carla       NaN   40.0   NaN
```

As duas vendas da Ana em fevereiro foram somadas (150 + 50). Repare que as colunas saem em **ordem alfabética** (`fev`, `jan`, `mar`), não em ordem de mês. Para uma ordem certa, use datas de verdade ou `reindex(columns=[...])`.

## Zeros em vez de `NaN`, e totais

```python
df.pivot_table(
    index="vendedor", columns="mes", values="total",
    aggfunc="sum", fill_value=0, margins=True, margins_name="Total",
)
# mes       fev  jan  mar  Total
# vendedor
# Ana       200  100    0    300
# Bruno       0   80   60    140
# Carla       0   40    0     40
# Total     200  220   60    480
```

- `fill_value=0` troca os `NaN`.
- `margins=True` adiciona a linha e a coluna de total.

## Várias funções

```python
df.pivot_table(index="vendedor", values="total", aggfunc=["sum", "count", "mean"])
#            sum count   mean
#          total total  total
# vendedor
# Ana        300     3  100.0
# Bruno      140     2   70.0
# Carla       40     1   40.0
```

## Mais de um nível nas linhas

```python
df.pivot_table(index=["vendedor", "categoria"], columns="mes",
               values="total", aggfunc="sum", fill_value=0)
```

## `pivot` x `pivot_table`

O `pivot` só reorganiza e **não** resume. Se existir mais de um valor para a mesma célula, dá erro:

```python
df.pivot(index="vendedor", columns="mes", values="total")
# ValueError: Index contains duplicate entries, cannot reshape
```

Use `pivot_table` quando for preciso somar ou tirar a média.

## O caminho de volta: `melt`

```python
tabela = df.pivot_table(index="vendedor", columns="mes", values="total", aggfunc="sum")

tabela.reset_index().melt(id_vars="vendedor", var_name="mes", value_name="total").dropna()
#   vendedor  mes  total
# 0      Ana  fev  200.0
# 3      Ana  jan  100.0
# 4    Bruno  jan   80.0
# 5    Carla  jan   40.0
# 7    Bruno  mar   60.0
```

Executado com pandas 3.1.2 e Python 3.12.
