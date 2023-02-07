---
title: "Filtrar linhas de um DataFrame com máscaras booleanas no pandas"
author: "bw3sley"
slug: "filter-dataframe-rows-with-boolean-masks"
tags:
  - python
  - pandas
  - dataframe
created_at: "2023-02-06"

---

# Filtrar linhas de um DataFrame com máscaras booleanas no pandas

No pandas, filtrar linhas é criar uma condição que vira uma série de `True`/`False` e usá-la como índice do DataFrame.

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

## Filtro simples

```python
pedidos[pedidos["status"] == "pago"]
#    id cliente status  total
# 0   1     Ana   pago  120.0
# 2   3     Ana   pago   45.5
# 4   5   Bruno   pago   99.9
```

## Combinar condições

Use `&` (e), `|` (ou) e `~` (não), sempre com **parênteses** em cada condição:

```python
pedidos[(pedidos["status"] == "pago") & (pedidos["total"] > 100)]
#    id cliente status  total
# 0   1     Ana   pago  120.0
```

Usar `and` no lugar de `&` não funciona:

```python
pedidos[pedidos["status"] == "pago" and pedidos["total"] > 100]
# ValueError: The truth value of a Series is ambiguous. Use a.empty, a.item(), a.any() or a.all().
```

## `isin` para vários valores

```python
pedidos[pedidos["status"].isin(["pago", "pendente"])]
```

## `query` para condições mais legíveis

```python
pedidos.query("status == 'pago' and total > 100")

minimo = 90
pedidos.query("total >= @minimo")["id"].tolist()
# [1, 4, 5]
```

Dentro do `query`, `and`/`or` funcionam, e `@` acessa variáveis do Python.

## Escolher linhas e colunas juntas com `loc`

```python
pedidos.loc[pedidos["status"] == "pago", ["id", "total"]]
#    id  total
# 0   1  120.0
# 2   3   45.5
# 4   5   99.9
```

Exemplos executados com pandas 3.1.
