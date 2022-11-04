---
title: "Evitar argumentos padrão mutáveis"
author: "bw3sley"
slug: "avoid-mutable-default-arguments"
tags:
  - python
  - functions
created_at: "2022-11-04"

---

# Evitar argumentos padrão mutáveis

Um valor padrão é criado quando a função é definida. Uma lista usada como padrão seria compartilhada entre chamadas que omitem esse argumento.

```python
def add_item(item, items=None):
    if items is None:
        items = []
    items.append(item)
    return items

print(add_item("a"))  # ["a"]
print(add_item("b"))  # ["b"]
```

Usar `None` permite criar uma lista nova em cada chamada sem lista fornecida.
