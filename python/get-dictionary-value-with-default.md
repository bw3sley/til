---
title: "Definir valor padrão para chave ausente com dict.get"
author: "bw3sley"
slug: "get-dictionary-value-with-default"
tags:
  - python
  - dictionaries
created_at: "2022-10-31"

---

# Definir valor padrão para chave ausente com dict.get

`dict.get()` retorna um valor padrão quando a chave não existe, sem lançar `KeyError`.

```python
user = {"name": "Ana", "nickname": None}

print(user.get("city", "Não informada"))  # Não informada
print(user.get("nickname", "Sem apelido"))  # None
```

O padrão só é usado para uma chave ausente, não quando ela existe com valor `None`.
