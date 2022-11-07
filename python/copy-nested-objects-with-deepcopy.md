---
title: "Copiar objetos aninhados com deepcopy"
author: "bw3sley"
slug: "copy-nested-objects-with-deepcopy"
tags:
  - python
  - lists
created_at: "2022-11-07"

---

# Copiar objetos aninhados com deepcopy

`copy.deepcopy()` cria uma cópia recursiva dos objetos aninhados, ao contrário de uma cópia rasa da lista.

```python
from copy import deepcopy

original = [[1, 2], [3, 4]]
copied = deepcopy(original)
copied[0].append(5)

print(original)  # [[1, 2], [3, 4]]
print(copied)    # [[1, 2, 5], [3, 4]]
```
