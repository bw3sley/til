---
title: "Nomear valores fixos com Enum"
author: "bw3sley"
slug: "name-fixed-values-with-enum"
tags:
  - python
  - enum
created_at: "2022-11-24"

---

# Nomear valores fixos com Enum

`Enum` define um conjunto fixo de valores nomeados, o que evita strings soltas pelo código.

```python
from enum import Enum

class Status(Enum):
    PENDING = "pending"
    PAID = "paid"

print(Status("paid"))          # Status.PAID
print(Status.PAID.value)       # paid
print(Status["PENDING"])       # Status.PENDING
print([s.name for s in Status])  # ['PENDING', 'PAID']

Status("x")
# ValueError: 'x' is not a valid Status
```

Compare com `is` ou `==` usando o membro, e não a string:

```python
status = Status.PAID

if status is Status.PAID:
    print("pagar")
```

Um valor inválido gera erro ao ser convertido, e não passa despercebido como uma string errada.
