---
title: "Verificar condições em uma sequência com any e all"
author: "bw3sley"
slug: "check-items-with-any-and-all"
tags:
  - python
  - iterables
created_at: "2022-10-28"

---

# Verificar condições em uma sequência com any e all

`any()` retorna `True` quando pelo menos um valor é verdadeiro; `all()` retorna `True` quando todos são verdadeiros.

```python
ages = [15, 18, 21]
has_adult = any(age >= 18 for age in ages)  # True
all_adults = all(age >= 18 for age in ages)  # False
```

Em uma sequência vazia, `any()` retorna `False` e `all()` retorna `True`.
