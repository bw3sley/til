---
title: "Resumir dados com `groupby` e agregação nomeada no pandas"
author: "bw3sley"
slug: "summarize-data-with-groupby-and-named-aggregation"
tags:
  - python
  - pandas
  - groupby
created_at: "2023-02-28"

---

# Resumir dados com `groupby` e agregação nomeada no pandas

`groupby` divide o DataFrame em grupos, e `agg` calcula um resumo de cada um. É o `GROUP BY` do pandas.

## Dados de exemplo

```python
import pandas as pd

pedidos = pd.DataFrame({
    "id": [1, 2, 3, 4, 5, 6],
    "cliente": ["Ana", "Bruno", "Ana", "Carla", "Bruno", "Ana"],
    "status": ["pago", "pendente", "pago", "cancelado", "pago", "pendente"],
    "total": [120.0, 80.0, 45.5, 200.0, 99.9, 60.0],
})
```

## Agregação nomeada

```python
resumo = pedidos.groupby("cliente").agg(
    pedidos=("id", "count"),
    total_gasto=("total", "sum"),
    ticket_medio=("total", "mean"),
)
#          pedidos  total_gasto  ticket_medio
# cliente
# Ana            3        225.5     75.166667
# Bruno          2        179.9     89.950000
# Carla          1        200.0    200.000000
```

Cada argumento é `nome_da_coluna_nova=("coluna_original", "função")`, e o resultado já sai com nomes claros.

## Ordenar e voltar `cliente` para coluna

O agrupamento vira o índice. Para tratá-lo como coluna normal, use `reset_index()`:

```python
resumo.sort_values("total_gasto", ascending=False).reset_index()
#   cliente  pedidos  total_gasto  ticket_medio
# 0   Ana           3        225.5     75.166667
# 1   Carla         1        200.0    200.000000
# 2   Bruno         2        179.9     89.950000
```

Ou use `as_index=False` direto no `groupby`:

```python
pedidos.groupby("status", as_index=False)["total"].sum()
#       status  total
# 0  cancelado  200.0
# 1       pago  265.4
# 2   pendente  140.0
```

## Agrupar por mais de uma coluna

```python
pedidos.groupby(["cliente", "status"])["total"].sum()
# cliente  status
# Ana      pago         165.5
#          pendente      60.0
# Bruno    pago          99.9
#          pendente      80.0
# Carla    cancelado    200.0
# Name: total, dtype: float64
```

Exemplos executados com pandas 3.1.
