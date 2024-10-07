---
title: "Criar cópias alteradas com `copy.replace`"
author: "bw3sley"
slug: "copy-immutable-objects-with-copy-replace"
tags:
  - python
  - copy
  - dataclasses
created_at: "2024-10-07"

---

# Criar cópias alteradas com `copy.replace`

No Python 3.13, a função `copy.replace()` cria uma **cópia** de um objeto trocando só os campos que você informar. É útil com objetos imutáveis, como dataclasses `frozen`, `namedtuple` e `datetime.date`.

## Exemplo: mudar o status de um pedido

```python
import copy
from dataclasses import dataclass

@dataclass(frozen=True)
class Pedido:
    id: int
    status: str
    total: float

p = Pedido(1, "pendente", 100.0)
q = copy.replace(p, status="pago")

p   # Pedido(id=1, status='pendente', total=100.0)
q   # Pedido(id=1, status='pago', total=100.0)
p is q   # False
```

O original continua intacto. Antes, era preciso usar `dataclasses.replace`, `_replace` (no `namedtuple`) ou o método `.replace()` de cada tipo, cada um com seu nome.

## Funciona com vários tipos

```python
from datetime import date
copy.replace(date(2024, 10, 7), day=31)   # datetime.date(2024, 10, 31)

from collections import namedtuple
N = namedtuple("N", "a b")
copy.replace(N(1, 2), b=9)                # N(a=1, b=9)
```

## Seus próprios tipos: `__replace__`

```python
class Y:
    def __init__(self, a): self.a = a
    def __replace__(self, **kw): return Y(kw.get("a", self.a))

copy.replace(Y(1), a=5).a   # 5
```

## Erros

```python
copy.replace(p, cliente="x")
# TypeError: Pedido.__init__() got an unexpected keyword argument 'cliente'

class X: ...
copy.replace(X(), a=2)
# TypeError: replace() does not support X objects
```

## Cuidados

- Só existe no Python 3.13 ou mais novo. No 3.12, `hasattr(copy, "replace")` é `False`.
- Uma classe comum precisa do método `__replace__`, senão dá `TypeError`.
- Para dataclasses, `dataclasses.replace(p, status="pago")` faz o mesmo em versões antigas.

Executado no Python 3.13.18 (imagem `python:3.13-alpine`) e conferido no 3.12.
