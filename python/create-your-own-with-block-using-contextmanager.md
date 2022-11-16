---
title: "Criar o seu próprio bloco with com contextmanager"
author: "bw3sley"
slug: "create-your-own-with-block-using-contextmanager"
tags:
  - python
  - contextlib
created_at: "2022-11-16"

---

# Criar o seu próprio bloco with com contextmanager

`@contextmanager` transforma uma função geradora em um gerenciador de contexto, usado com `with`. O código antes do `yield` roda na entrada e o do `finally` roda na saída, mesmo com erro.

```python
import time
from contextlib import contextmanager

@contextmanager
def timer(label):
    start = time.perf_counter()
    try:
        yield
    finally:
        print(f"{label} terminou")

with timer("pedido"):
    print("processando")

# processando
# pedido terminou
```

O valor do `yield` vira a variável do `as`:

```python
@contextmanager
def open_connection():
    connection = {"open": True}
    try:
        yield connection
    finally:
        connection["open"] = False

with open_connection() as conn:
    print(conn["open"])   # True
```

É mais simples que escrever uma classe com `__enter__` e `__exit__`.
