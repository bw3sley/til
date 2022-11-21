---
title: "Guardar resultados de funções com lru_cache"
author: "bw3sley"
slug: "cache-function-results-with-lru-cache"
tags:
  - python
  - functools
created_at: "2022-11-21"

---

# Guardar resultados de funções com lru_cache

`@lru_cache` guarda os resultados de uma função pelos argumentos usados. Chamadas repetidas com os mesmos argumentos voltam do cache.

```python
from functools import lru_cache

calls = 0

@lru_cache(maxsize=None)
def fib(n):
    global calls
    calls += 1
    return n if n < 2 else fib(n - 1) + fib(n - 2)

print(fib(30))        # 832040
print(calls)          # 31 (sem cache seriam mais de 1,6 milhão)
print(fib.cache_info())
# CacheInfo(hits=28, misses=31, maxsize=None, currsize=31)
```

- `maxsize` limita o cache (por padrão, 128); `None` não tem limite.
- Os argumentos precisam ser hasháveis, então listas não servem como argumento.
- `fib.cache_clear()` esvazia o cache.

Use com funções puras, que sempre devolvem o mesmo resultado para os mesmos argumentos.
