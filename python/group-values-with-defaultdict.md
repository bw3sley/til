---
title: "Agrupar valores com defaultdict"
author: "bw3sley"
slug: "group-values-with-defaultdict"
tags:
  - python
  - collections
created_at: "2022-11-03"

---

# Agrupar valores com defaultdict

`defaultdict(list)` cria uma lista vazia ao acessar com colchetes uma chave ausente, permitindo adicionar valores por grupo.

```python
from collections import defaultdict

orders = [
    ("Ana", 50),
    ("Bruno", 30),
    ("Ana", 20),
    ("Carla", 80),
    ("Bruno", 10),
]

totals_by_customer = defaultdict(list)
for customer, value in orders:
    totals_by_customer[customer].append(value)

print(dict(totals_by_customer))
# {"Ana": [50, 20], "Bruno": [30, 10], "Carla": [80]}
```
