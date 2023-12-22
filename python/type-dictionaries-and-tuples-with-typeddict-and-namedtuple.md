---
title: "Tipar dicionários e tuplas com `TypedDict` e `NamedTuple`"
author: "bw3sley"
slug: "type-dictionaries-and-tuples-with-typeddict-and-namedtuple"
tags:
  - python
  - typing
  - data-structures
created_at: "2023-12-22"

---

# Tipar dicionários e tuplas com `TypedDict` e `NamedTuple`

Dicionários e tuplas simples não dizem o que tem dentro. `TypedDict` e `NamedTuple` descrevem a forma dos dados.

## `TypedDict`: um dicionário com formato

```python
from typing import TypedDict

class Pedido(TypedDict):
    id: int
    cliente: str

p: Pedido = {"id": 1, "cliente": "Ana"}

print(p)        # {'id': 1, 'cliente': 'Ana'}
print(type(p))  # <class 'dict'>
```

Em tempo de execução, `p` é um `dict` comum. A checagem acontece no editor e no `mypy` (que apontariam um campo faltando ou do tipo errado). O Python em si não valida nada.

Serve para dados que já vêm como dicionário, como o JSON de uma API.

## `NamedTuple`: uma tupla com nomes

```python
from typing import NamedTuple

class Cliente(NamedTuple):
    nome: str
    cidade: str = "Recife"

c = Cliente("Ana")

c                       # Cliente(nome='Ana', cidade='Recife')
c.nome                  # 'Ana'
c[1]                    # 'Recife' (ainda funciona como tupla)
c._replace(cidade="Natal")  # Cliente(nome='Ana', cidade='Natal')
c._asdict()             # {'nome': 'Ana', 'cidade': 'Recife'}

nome, cidade = c        # desempacota como tupla
```

## Imutável

```python
c.nome = "x"
# AttributeError: can't set attribute
```

Para "alterar", `_replace` cria uma cópia nova.

## Qual usar?

| Preciso de… | Use |
|---|---|
| dados que já são dicionário (JSON) | `TypedDict` |
| um valor pequeno e imutável, com nomes | `NamedTuple` |
| um objeto com métodos e valores alteráveis | `dataclass` |

Exemplos executados no Python 3.12.
