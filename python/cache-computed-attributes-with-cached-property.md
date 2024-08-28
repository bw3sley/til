---
title: "Guardar um atributo calculado com `functools.cached_property`"
author: "bw3sley"
slug: "cache-computed-attributes-with-cached-property"
tags:
  - python
  - functools
  - performance
created_at: "2024-08-29"

---

# Guardar um atributo calculado com `functools.cached_property`

`@cached_property` transforma um método em um atributo que é calculado **na primeira leitura** e guardado. As leituras seguintes não recalculam.

## Exemplo

```python
from functools import cached_property

class Relatorio:
    def __init__(self, pedidos):
        self.pedidos = pedidos

    @cached_property
    def total(self):
        print("calculando...")
        return sum(p["valor"] for p in self.pedidos)

r = Relatorio([{"valor": 100}, {"valor": 50}])
r.total   # imprime "calculando..." e retorna 150
r.total   # retorna 150, sem recalcular
```

Com `@property`, a conta rodaria **a cada acesso**.

## Recalcular quando precisar

O valor fica no `__dict__` da instância. Apagar o atributo reinicia o cache:

```python
del r.total
r.total   # calcula de novo
```

## Cuidados

- Não funciona com `__slots__` sem `__dict__`: dá `TypeError: No '__dict__' attribute on 'S' instance to cache 'y' property.`
- Se o método levantar uma exceção, **nada é guardado**, e a próxima leitura tenta de novo.
- O valor não acompanha mudanças: se `r.pedidos` mudar, o `total` guardado fica velho até um `del`.
- É por instância. Para cache de funções, use `functools.cache` ou `lru_cache`.

Executado no Python 3.12.
