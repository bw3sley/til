---
title: "Combinar DataFrames com `merge` (como um JOIN) no pandas"
author: "bw3sley"
slug: "combine-dataframes-with-merge"
tags:
  - python
  - pandas
  - merge
created_at: "2023-02-14"

---

# Combinar DataFrames com `merge` (como um JOIN) no pandas

`DataFrame.merge` faz o equivalente a um `JOIN` de SQL: junta duas tabelas por uma coluna em comum.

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

```python
clientes = pd.DataFrame({
    "cliente": ["Ana", "Bruno", "Diego"],
    "cidade": ["Recife", "Santos", "Natal"],
})
```

Repare que Carla tem pedido mas não está em `clientes`, e Diego está em `clientes` mas não tem pedido.

## `how="left"`: manter todos os pedidos

```python
pedidos.merge(clientes, on="cliente", how="left")
#    id cliente     status  total  cidade
# 0   1     Ana       pago  120.0  Recife
# 1   2   Bruno   pendente   80.0  Santos
# 2   3     Ana       pago   45.5  Recife
# 3   4   Carla  cancelado  200.0     NaN
# 4   5   Bruno       pago   99.9  Santos
# 5   6     Ana   pendente   60.0  Recife
```

A Carla ficou com `NaN` na cidade, porque não existe em `clientes`.

## `how="inner"` (padrão): só quem existe nos dois

```python
pedidos.merge(clientes, on="cliente", how="inner").shape
# (5, 5)
```

Os 6 pedidos viraram 5, porque o da Carla sumiu sem aviso.

## `indicator=True`: achar quem não casou

```python
m = pedidos.merge(clientes, on="cliente", how="left", indicator=True)
m[m["_merge"] == "left_only"][["id", "cliente"]]
#    id cliente
# 3   4   Carla
```

## `validate`: evitar duplicar linhas sem perceber

Se `clientes` tiver a mesma pessoa duas vezes, cada pedido dela é duplicado:

```python
dup = pd.DataFrame({"cliente": ["Ana", "Ana"], "cidade": ["Recife", "Olinda"]})

pedidos.merge(dup, on="cliente", how="left").shape
# (9, 5)   (eram 6 pedidos)
```

Com `validate`, o pandas avisa:

```python
pedidos.merge(dup, on="cliente", validate="many_to_one")
# MergeError: Merge keys are not unique in right dataset; not a many-to-one merge
```

Exemplos executados com pandas 3.1.
