---
title: "Gerar um número inteiro aleatório com randint"
author: "bw3sley"
slug: "generate-random-integers-with-randint"
tags:
  - python
  - random
created_at: "2022-10-21"

---

# Gerar um número inteiro aleatório com randint

`random.randint(a, b)` gera um inteiro entre `a` e `b`, incluindo os dois limites.

```python
import random

number = random.randint(0, 9)
print(number)  # um inteiro de 0 a 9
```

Para valores de segurança, como tokens, use o módulo `secrets`.
