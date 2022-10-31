---
title: "Ordenar valores com sorted e key"
author: "bw3sley"
slug: "sort-values-with-sorted-key"
tags:
  - python
  - lists
created_at: "2022-10-31"

---

# Ordenar valores com sorted e key

`sorted()` cria uma nova lista ordenada. O argumento `key` define o valor usado para comparar cada item.

```python
people = [{"name": "Ana", "age": 30}, {"name": "Bia", "age": 20}]
ordered = sorted(people, key=lambda person: person["age"])

print([person["name"] for person in ordered])  # ["Bia", "Ana"]
```

A lista original não é reordenada.
