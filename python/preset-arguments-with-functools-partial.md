---
title: "Fixar argumentos de uma função com `functools.partial`"
author: "bw3sley"
slug: "preset-arguments-with-functools-partial"
tags:
  - python
  - functools
  - functions
created_at: "2023-12-11"

---

# Fixar argumentos de uma função com `functools.partial`

`functools.partial` cria uma nova função a partir de outra, com alguns argumentos já preenchidos.

## Preço com desconto fixo

```python
from functools import partial

def preco_final(preco, desconto, imposto):
    return round(preco * (1 - desconto) * (1 + imposto), 2)

promo_10 = partial(preco_final, desconto=0.1)

promo_10(100, imposto=0.05)   # 94.5
```

`promo_10` é uma função nova que já sabe o `desconto`. Só falta informar o resto.

## Inspecionar

```python
promo_10.func.__name__   # 'preco_final'
promo_10.keywords        # {'desconto': 0.1}
```

## Com `map`

`map` passa um argumento por vez, e o `partial` preenche o resto:

```python
list(map(partial(round, ndigits=1), [1.26, 2.34]))
# [1.3, 2.3]
```

## Mudar a base de `int`

```python
binario = partial(int, base=2)

binario("101")   # 5
```

## Argumentos posicionais

Argumentos posicionais fixados entram **no começo**:

```python
def calcular(base, taxa):
    return base * taxa

dobro = partial(calcular, 2)
dobro(5)   # 10 (base=2, taxa=5)
```

Se o argumento que você quer fixar não é o primeiro, use o nome (`taxa=2`), como no exemplo do desconto.

## `partial` ou `lambda`?

```python
promo_10 = partial(preco_final, desconto=0.1)
promo_10 = lambda preco, imposto: preco_final(preco, 0.1, imposto)
```

Fazem a mesma coisa. O `partial` é mais curto e deixa explícito o que foi fixado, enquanto o `lambda` serve melhor quando há alguma lógica extra.

Exemplos executados no Python 3.12.
