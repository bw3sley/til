---
title: "Tratar erros de conversão com try e except"
author: "bw3sley"
slug: "handle-conversion-errors-with-try-except"
tags:
  - python
  - errors
created_at: "2022-10-25"

---

# Tratar erros de conversão com try e except

`int()` lança `ValueError` quando a string não representa um número inteiro. É possível tratar esse erro com `try` e `except`.

```python
value = "abc"

try:
    number = int(value)
    print(number)
except ValueError:
    print("Informe um número inteiro válido.")
```
