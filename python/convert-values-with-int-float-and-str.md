---
title: "Converter valores com int, float e str"
author: "bw3sley"
slug: "convert-values-with-int-float-and-str"
tags:
  - python
  - types
created_at: "2022-10-20"

---

# Converter valores com int, float e str

`int`, `float` e `str` convertem valores para inteiro, ponto flutuante e string, respectivamente.

```python
quantity = int("12")     # 12
price = float("3.5")     # 3.5
label = str(quantity)    # "12"
```

Uma string numérica inválida, como `int("abc")`, lança `ValueError`.
