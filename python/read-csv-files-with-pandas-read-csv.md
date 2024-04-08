---
title: "Ler arquivos CSV com `pandas.read_csv`"
author: "bw3sley"
slug: "read-csv-files-with-pandas-read-csv"
tags:
  - python
  - pandas
  - csv
created_at: "2024-04-08"

---

# Ler arquivos CSV com `pandas.read_csv`

`pd.read_csv` carrega um CSV em um DataFrame. O padrão funciona para arquivos simples, mas exportações reais (de planilha ou de ERP) quase sempre pedem alguns parâmetros.

## Arquivo de exemplo

Uma exportação brasileira: separador `;`, decimal com vírgula, milhar com ponto e um `N/A` no meio.

```text
id;cliente;data;total;status
1;Ana;2024-03-01;"1.250,50";pago
2;Bruno;2024-03-02;"89,90";pendente
3;Carla;;"300,00";pago
4;Ana;2024-03-05;"N/A";cancelado
```

## Ler sem parâmetros

```python
import pandas as pd

df = pd.read_csv("pedidos.csv")
```

O pandas espera `,` como separador. Como o arquivo usa `;`, ele lê tudo como **uma coluna só** e `df.shape` mostra `(4, 1)`.

## Ler com os parâmetros certos

```python
df = pd.read_csv(
    "pedidos.csv",
    sep=";",
    decimal=",",
    thousands=".",
    parse_dates=["data"],
    na_values=["N/A"],
    dtype={"status": "category"},
    index_col="id",
)
#    cliente       data   total     status
# id
# 1      Ana 2024-03-01  1250.5       pago
# 2    Bruno 2024-03-02    89.9   pendente
# 3    Carla        NaT   300.0       pago
# 4      Ana 2024-03-05     NaN  cancelado
```

- `sep`: o separador de colunas.
- `decimal` e `thousands`: transformam `"1.250,50"` em `1250.5`. Sem eles, a coluna `total` fica como texto.
- `parse_dates`: converte a coluna para data. O campo vazio vira `NaT` (a data ausente).
- `na_values`: textos extras que contam como valor ausente. O `N/A` virou `NaN`.
- `dtype`: força o tipo da coluna. `category` economiza memória em colunas com poucos valores repetidos.
- `index_col`: usa uma coluna como índice.

## Ler só parte do arquivo

```python
pd.read_csv("pedidos.csv", sep=";", usecols=["id", "total"])  # só duas colunas
pd.read_csv("pedidos.csv", sep=";", nrows=2)                  # só as 2 primeiras linhas
```

## Arquivos grandes: `chunksize`

Com `chunksize`, o pandas devolve pedaços em vez do arquivo inteiro:

```python
for parte in pd.read_csv("pedidos.csv", sep=";", chunksize=2):
    print(len(parte), list(parte["id"]))
# 2 [1, 2]
# 2 [3, 4]
```

Cada `parte` é um DataFrame. Dá para somar ou filtrar pedaço por pedaço sem carregar tudo na memória.

## Cuidados

- Se o arquivo vier em Latin-1 (comum em exportações antigas), use `encoding="latin-1"`.
- No pandas 3, colunas de texto aparecem com o tipo `str`. Em versões anteriores, o tipo era `object`.

Executado com pandas 3.1.2 e Python 3.12.
