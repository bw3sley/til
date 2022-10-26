---
title: "Criar listas com list comprehension"
author: "bw3sley"
slug: "create-lists-with-list-comprehensions"
tags:
  - python
  - lists
created_at: "2022-10-26"

---

# Criar listas com list comprehension

Uma list comprehension cria uma nova lista a partir de uma expressão aplicada a cada item. Também é possível filtrar os itens com `if`.

```python
numbers = [1, 2, 3, 4]
even_doubles = [number * 2 for number in numbers if number % 2 == 0]

print(even_doubles)  # [4, 8]
```
