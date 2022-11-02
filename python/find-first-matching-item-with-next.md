---
title: "Encontrar o primeiro item correspondente com next"
author: "bw3sley"
slug: "find-first-matching-item-with-next"
tags:
  - python
  - iterables
created_at: "2022-11-02"

---

# Encontrar o primeiro item correspondente com next

`next()` retorna o primeiro valor de um iterador. Com uma expressão geradora, é possível procurar um item e definir um padrão caso nenhum corresponda.

```python
ages = [15, 18, 21]
adult = next((age for age in ages if age >= 18), None)
print(adult)  # 18
```

Sem o segundo argumento, um iterador esgotado lança `StopIteration`.
