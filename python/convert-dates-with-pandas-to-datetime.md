---
title: "Converter texto em datas com `pd.to_datetime`"
author: "bw3sley"
slug: "convert-dates-with-pandas-to-datetime"
tags:
  - python
  - pandas
  - dates
created_at: "2024-05-03"

---

# Converter texto em datas com `pd.to_datetime`

Datas que chegam de CSV, planilhas ou APIs costumam ser texto. `pd.to_datetime` converte para o tipo data, o que habilita ordenar, filtrar por período e agrupar por mês.

## Formato brasileiro: `dayfirst` ou `format`

```python
import pandas as pd

datas = pd.Series(["15/03/2024", "02/04/2024", "31/12/2024"])

pd.to_datetime(datas, dayfirst=True).tolist()
# [Timestamp('2024-03-15'), Timestamp('2024-04-02'), Timestamp('2024-12-31')]

pd.to_datetime(datas, format="%d/%m/%Y")   # mesmo resultado, mais estrito
```

Sem ajuda, o pandas assume mês primeiro, o que gera erro silencioso em datas ambíguas:

```python
pd.to_datetime(pd.Series(["01/02/2024"])).tolist()
# [Timestamp('2024-01-02')]       ← 2 de janeiro

pd.to_datetime(pd.Series(["01/02/2024"]), dayfirst=True).tolist()
# [Timestamp('2024-02-01')]       ← 1º de fevereiro
```

Prefira `format=`: ele dá erro quando o texto não bate, em vez de adivinhar.

## Dados sujos: `errors="coerce"`

```python
ruins = pd.Series(["2024-03-15", "ontem", "2024-13-01"])

pd.to_datetime(ruins, format="%Y-%m-%d")
# ValueError: time data "ontem" doesn't match format "%Y-%m-%d"

r = pd.to_datetime(ruins, format="%Y-%m-%d", errors="coerce")
# [Timestamp('2024-03-15'), NaT, NaT]
r.isna().sum()   # 2
```

Com `coerce`, o que não converte vira `NaT` (data ausente). Contar os `NaT` mostra quantas linhas estavam ruins.

## Extrair partes com `.dt`

```python
d = pd.to_datetime(pd.Series(["2024-03-15 10:30", "2024-04-02 22:05"]))

d.dt.year.tolist()           # [2024, 2024]
d.dt.month.tolist()          # [3, 4]
d.dt.day_name().tolist()     # ['Friday', 'Tuesday']
d.dt.to_period("M").astype(str).tolist()   # ['2024-03', '2024-04']
d.dt.normalize().tolist()    # zera a hora: [Timestamp('2024-03-15'), Timestamp('2024-04-02')]
```

## Diferença entre datas

```python
d[1] - d[0]        # Timedelta('18 days 11:35:00')
(d[1] - d[0]).days # 18
```

## Agrupar vendas por mês

```python
df = pd.DataFrame({
    "data": pd.to_datetime(["2024-03-15", "2024-03-20", "2024-04-02"]),
    "total": [100, 50, 80],
})

df.groupby(df["data"].dt.to_period("M"))["total"].sum()
# data
# 2024-03    150
# 2024-04     80
```

## Timestamp em segundos e fuso

```python
pd.to_datetime(pd.Series([1710500000]), unit="s").tolist()
# [Timestamp('2024-03-15 10:53:20')]

pd.to_datetime(pd.Series(["2024-03-15T10:00:00-03:00"])).dt.tz
# UTC-03:00
```

Executado com pandas 3.1.2 e Python 3.12.
