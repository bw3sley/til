---
title: "Comparar identidade e igualdade com is e =="
author: "bw3sley"
slug: "compare-identity-and-equality"
tags:
  - python
  - objects
created_at: "2022-11-07"

---

# Comparar identidade e igualdade com is e ==

`==` compara valores; `is` verifica se as duas referências apontam para o mesmo objeto.

```python
first = [1, 2]
second = [1, 2]
alias = first

print(first == second)  # True
print(first is second)  # False
print(first is alias)   # True
```

Para verificar ausência representada por `None`, use `value is None`.
