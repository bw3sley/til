---
title: "Economizar memória em dataclasses com `slots=True`"
author: "bw3sley"
slug: "save-memory-with-dataclass-slots"
tags:
  - python
  - dataclasses
  - performance
created_at: "2024-09-26"

---

# Economizar memória em dataclasses com `slots=True`

Por padrão, todo objeto Python guarda seus atributos em um dicionário (`__dict__`). Com `@dataclass(slots=True)`, a dataclass usa `__slots__`: uma estrutura fixa, sem dicionário por objeto. Isso gasta menos memória e impede atributos criados por engano.

## Exemplo

```python
from dataclasses import dataclass

@dataclass
class A:
    id: int
    total: float

@dataclass(slots=True)
class B:
    id: int
    total: float

hasattr(A(1, 2), "__dict__")   # True
hasattr(B(1, 2), "__dict__")   # False
B.__slots__                    # ('id', 'total')
```

O dicionário de um objeto `A` já pesa `288` bytes (`sys.getsizeof(A(1, 2).__dict__)` no Python 3.12), e o `B` não tem esse custo. Com muitos objetos (milhões de linhas de pedidos), a economia aparece.

## Atributo novo vira erro

```python
b = B(1, 2.0)
b.desconto = 1
# AttributeError: 'B' object has no attribute 'desconto'
```

Com um `__dict__`, o erro de digitação (`b.descont = 1`) criaria um atributo novo e silencioso.

## Combina com `frozen`

```python
@dataclass(slots=True, frozen=True)
class P:
    id: int

P(1).id = 2   # FrozenInstanceError
```

## Cuidados

- `slots=True` exige o Python 3.10 ou mais novo.
- Não dá para criar atributos que não foram declarados, nem usar `@cached_property` (precisa de `__dict__`).
- O `slots=True` **cria uma classe nova**. Uma referência feita dentro do decorador (como `super()` sem argumentos) pode se comportar diferente.
- Para poucos objetos, o ganho é desprezível. Meça com `tracemalloc` se a memória for um problema.

Executado no Python 3.12. O custo de memória citado é só o do dicionário, e não uma medição completa do objeto.
