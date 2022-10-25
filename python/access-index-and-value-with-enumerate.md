---
title: "Acessar índice e valor de uma lista com enumerate"
author: "bw3sley"
slug: "access-index-and-value-with-enumerate"
tags:
  - python
  - lists
created_at: "2022-10-25"

---

# Acessar índice e valor de uma lista com enumerate

`enumerate()` entrega o índice e o valor de cada item durante a iteração.

```python
names = ["Ana", "Bia"]

for index, name in enumerate(names):
    print(index, name)
# 0 Ana
# 1 Bia
```

Para iniciar a contagem em outro número, use `enumerate(names, start=1)`.
