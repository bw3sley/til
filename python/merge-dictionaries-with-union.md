---
title: "Combinar dicionários com o operador de união"
author: "bw3sley"
slug: "merge-dictionaries-with-union"
tags:
  - python
  - dictionaries
created_at: "2022-11-04"

---

# Combinar dicionários com o operador de união

No Python 3.9 ou superior, `|` cria um novo dicionário com as entradas dos dois operandos. Em chaves repetidas, prevalece o valor da direita.

```python
defaults = {"theme": "light", "page_size": 10}
preferences = {"theme": "dark"}
settings = defaults | preferences

print(settings)  # {"theme": "dark", "page_size": 10}
```
