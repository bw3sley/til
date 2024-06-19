---
title: "Contar valores com `value_counts` no pandas"
author: "bw3sley"
slug: "count-values-with-value-counts"
tags:
  - python
  - pandas
  - data-analysis
created_at: "2024-06-21"

---

# Contar valores com `value_counts` no pandas

`value_counts` conta quantas vezes cada valor aparece em uma coluna, já ordenado do mais frequente para o menos frequente. É a primeira coisa a rodar para entender uma coluna de categorias.

## Dados de exemplo

```python
import pandas as pd

df = pd.DataFrame({
    "status": ["pago", "pendente", "pago", "cancelado", "pago", "pendente"],
    "cidade": ["Recife", "Natal", "Recife", "Natal", "Recife", None],
})
```

## Contagem

```python
df["status"].value_counts()
# status
# pago         3
# pendente     2
# cancelado    1
# Name: count, dtype: int64
```

## Em porcentagem

```python
df["status"].value_counts(normalize=True).round(2)
# status
# pago         0.50
# pendente     0.33
# cancelado    0.17
# Name: proportion, dtype: float64
```

## Valores ausentes

Por padrão, o `NaN` não é contado. Para ver quantos faltam, use `dropna=False`:

```python
df["cidade"].value_counts(dropna=False)
# cidade
# Recife    3
# Natal     2
# NaN       1
# Name: count, dtype: int64
```

## Os mais comuns

```python
df["status"].value_counts().head(2)
# pago        3
# pendente    2

df["status"].value_counts().idxmax()
# 'pago'
```

## Combinação de colunas

Chamado no DataFrame, conta as **combinações** de valores. Linhas com valor ausente são ignoradas:

```python
df.value_counts(["cidade", "status"])
# cidade  status
# Recife  pago         3
# Natal   pendente     1
#         cancelado    1
```

## Virar tabela normal

O resultado é uma `Series`. Para tabela com duas colunas:

```python
df["status"].value_counts().reset_index()
#       status  count
# 0       pago      3
# 1   pendente      2
# 2  cancelado      1
```

## Diferença para `nunique` e `unique`

```python
df["status"].nunique()          # 3  (quantos valores diferentes)
df["status"].unique().tolist()  # ['pago', 'pendente', 'cancelado']
```

## Cuidados

- Nomes das colunas do resultado mudaram no pandas 2.0: o índice usa o nome da coluna original e os números aparecem em `count`. Em versões anteriores, o nome era a própria coluna e o `reset_index` gerava `index`.
- Para uma coluna numérica contínua (como `total`), a contagem de cada valor exato não ajuda. Use `pd.cut` para criar faixas e conte as faixas.

Executado com pandas 3.1.2 e Python 3.12.
