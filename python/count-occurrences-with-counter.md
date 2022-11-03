---
title: "Contar ocorrências com Counter"
author: "bw3sley"
slug: "count-occurrences-with-counter"
tags:
  - python
  - collections
created_at: "2022-11-03"

---

# Contar ocorrências com Counter

`collections.Counter` conta os itens de um iterável e permite consultar a quantidade de cada valor.

```python
from collections import Counter

counts = Counter(["maçã", "pera", "maçã"])
print(counts["maçã"])  # 2
print(counts["uva"])   # 0
```
