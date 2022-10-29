---
title: "Remover duplicatas de uma lista preservando a ordem"
author: "bw3sley"
slug: "remove-duplicates-preserving-order"
tags:
  - python
  - lists
created_at: "2022-10-28"

---

# Remover duplicatas de uma lista preservando a ordem

`dict.fromkeys()` usa os valores como chaves únicas, preservando a ordem da primeira ocorrência. Os valores precisam ser hashable, como números e strings.

```python
numbers = [3, 1, 3, 2, 1]
unique = list(dict.fromkeys(numbers))

print(unique)  # [3, 1, 2]
```

`set(numbers)` também elimina duplicatas, mas não garante essa ordem.
