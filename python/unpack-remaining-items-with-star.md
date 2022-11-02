---
title: "Capturar itens restantes no desempacotamento com asterisco"
author: "bw3sley"
slug: "unpack-remaining-items-with-star"
tags:
  - python
  - iterables
created_at: "2022-11-01"

---

# Capturar itens restantes no desempacotamento com asterisco

Ao desempacotar uma sequência, um nome com `*` recebe os itens restantes em uma lista.

```python
first, *middle, last = [10, 20, 30, 40]

print(first)   # 10
print(middle)  # [20, 30]
print(last)    # 40
```

Se não houver itens entre o primeiro e o último, `middle` será uma lista vazia.
