---
title: "Anotar tipos com type hints"
author: "bw3sley"
slug: "annotate-types-with-type-hints"
tags:
  - python
  - typing
created_at: "2022-11-14"

---

# Anotar tipos com type hints

Type hints documentam os tipos esperados e permitem que editores e ferramentas como `mypy` achem erros, mas o Python **não** os impõe na execução.

```python
from typing import Optional

def find(order_id: int, orders: list[dict]) -> Optional[dict]:
    return next((o for o in orders if o["id"] == order_id), None)

find(1, [{"id": 1}])   # {'id': 1}
find(2, [])            # None
```

- `list[str]`, `dict[str, int]`: tipos genéricos nativos (Python 3.9+).
- `Optional[dict]`: dicionário ou `None`.
- `float | None`: forma mais curta do mesmo (Python 3.10+).

```python
def total(values: list[float] | None = None) -> float:
    return sum(values or [])

total([1.5, 2])   # 3.5
```

Chamar `find("x", [])` roda normalmente, e só o `mypy` ou o editor avisariam do tipo errado.
