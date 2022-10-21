---
title: "Criar classes de dados com dataclass"
author: "bw3sley"
slug: "create-data-classes-with-dataclass"
tags:
  - python
  - dataclasses
created_at: "2022-10-21"

---

# Criar classes de dados com dataclass

`@dataclass` gera `__init__`, `__repr__` e `__eq__` a partir dos atributos anotados.

```python
from dataclasses import dataclass, field, asdict

@dataclass
class Order:
    id: int
    customer: str
    items: list[str] = field(default_factory=list)
    paid: bool = False

order = Order(1, "Ana")

print(order)                       # Order(id=1, customer='Ana', items=[], paid=False)
print(order == Order(1, "Ana"))    # True
print(asdict(order))               # {'id': 1, 'customer': 'Ana', 'items': [], 'paid': False}
```

Listas e dicionários precisam de `field(default_factory=...)`; usar `items: list = []` direto gera erro.

Com `frozen=True`, a instância não pode ser alterada:

```python
@dataclass(frozen=True)
class Point:
    x: int

Point(1).x = 2   # FrozenInstanceError
```
