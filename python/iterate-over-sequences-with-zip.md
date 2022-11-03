---
title: "Percorrer sequências juntas com zip"
author: "bw3sley"
slug: "iterate-over-sequences-with-zip"
tags:
  - python
  - iterables
created_at: "2022-11-02"

---

# Percorrer sequências juntas com zip

`zip()` combina os itens na mesma posição de cada sequência. Por padrão, a iteração termina quando a sequência mais curta acaba.

```python
names = ["Ana", "Bia", "Caio"]
grades = [9, 8]

for name, grade in zip(names, grades):
    print(name, grade)
# Ana 9
# Bia 8
```
