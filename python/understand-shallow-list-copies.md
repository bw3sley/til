---
title: "Entender cópias rasas de listas"
author: "bw3sley"
slug: "understand-shallow-list-copies"
tags:
  - python
  - lists
created_at: "2022-11-01"

---

# Entender cópias rasas de listas

`list.copy()` cria uma nova lista, mas os objetos dentro dela continuam sendo compartilhados com a lista original.

```python
original = [[1, 2], [3, 4]]
copy = original.copy()
copy[0].append(5)

print(original)  # [[1, 2, 5], [3, 4]]
```

Para copiar também os objetos aninhados, use `copy.deepcopy()` quando esse comportamento for necessário.
