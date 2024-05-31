---
title: "Tratar valores ausentes com `fillna` e `dropna` no pandas"
author: "bw3sley"
slug: "handle-missing-data-with-fillna-and-dropna"
tags:
  - python
  - pandas
  - data-cleaning
created_at: "2024-05-28"

---

# Tratar valores ausentes com `fillna` e `dropna` no pandas

Dados reais têm buracos: cliente sem cidade, pedido sem total. No pandas, o valor ausente é `NaN` (e `NaT` para datas). Duas decisões: **remover** as linhas ou **preencher** o valor.

## Dados de exemplo

```python
import pandas as pd
import numpy as np

df = pd.DataFrame({
    "cliente": ["Ana", "Bruno", None, "Carla"],
    "total":   [120.5, np.nan, 80.0, np.nan],
    "cupom":   [None, None, "BF10", None],
    "cidade":  ["Recife", "Natal", None, "Recife"],
})
```

## Contar o que falta

```python
df.isna().sum().to_dict()
# {'cliente': 1, 'total': 2, 'cupom': 3, 'cidade': 1}
```

## Remover com `dropna`

Sem argumentos, remove a linha que tiver **qualquer** ausente. Aqui, todas as linhas têm algum buraco:

```python
df.dropna()
# Empty DataFrame
```

Por isso, restrinja às colunas importantes:

```python
df.dropna(subset=["cliente"])
#   cliente  total cupom  cidade
# 0     Ana  120.5   NaN  Recife
# 1   Bruno    NaN   NaN   Natal
# 3   Carla    NaN   NaN  Recife
```

Outras formas:

```python
df.dropna(how="all", subset=["total", "cupom"])  # remove só se as duas estiverem vazias
df.dropna(thresh=3)                              # mantém linhas com pelo menos 3 valores preenchidos
```

## Preencher com `fillna`

Passe um dicionário para usar um valor diferente por coluna:

```python
df.fillna({"total": 0, "cupom": "sem cupom", "cliente": "desconhecido"})
#         cliente  total      cupom  cidade
# 0           Ana  120.5  sem cupom  Recife
# 1         Bruno    0.0  sem cupom   Natal
# 2  desconhecido   80.0       BF10     NaN
# 3         Carla    0.0  sem cupom  Recife
```

A coluna `cidade` ficou de fora, então o `NaN` permanece.

## Preencher com um cálculo

```python
df["total"].fillna(df["total"].mean()).tolist()
# [120.5, 100.25, 80.0, 100.25]

df["cidade"].fillna(df["cidade"].mode()[0]).tolist()
# ['Recife', 'Natal', 'Recife', 'Recife']
```

A média só serve para valores numéricos. Para texto, a moda (valor mais comum) é uma opção.

## Séries no tempo: repetir ou interpolar

```python
x = pd.DataFrame({"d": [1, np.nan, np.nan, 4]})

x.ffill()["d"].tolist()        # [1.0, 1.0, 1.0, 4.0]  repete o último valor
x.bfill()["d"].tolist()        # [1.0, 4.0, 4.0, 4.0]  usa o próximo valor
x.interpolate()["d"].tolist()  # [1.0, 2.0, 3.0, 4.0]  linha reta entre os pontos
```

## Ver quem está faltando antes de decidir

```python
df[df["total"].isna()]["cliente"].tolist()
# ['Bruno', 'Carla']
```

## Cuidados

- Preencher com `0` muda médias e somas. Um total ausente não é um total igual a zero. Considere manter o `NaN` e deixar o pandas ignorá-lo nas contas (`sum` e `mean` já ignoram `NaN`).
- `dropna` e `fillna` devolvem um DataFrame novo. Atribua o resultado (`df = df.dropna(...)`).

Executado com pandas 3.1.2 e Python 3.12.
