---
title: "Rodar chamadas ao mesmo tempo com `asyncio.gather`"
author: "bw3sley"
slug: "run-concurrent-calls-with-asyncio-gather"
tags:
  - python
  - asyncio
  - concurrency
created_at: "2023-04-11"

---

# Rodar chamadas ao mesmo tempo com `asyncio.gather`

`asyncio.gather` executa várias corrotinas ao mesmo tempo e devolve os resultados na ordem em que foram passadas.

## Três consultas lentas em paralelo

```python
import asyncio, time

async def buscar(nome, atraso, falhar=False):
    await asyncio.sleep(atraso)   # simula uma chamada de rede
    if falhar:
        raise ValueError(f"{nome} falhou")
    return f"{nome} ok"

async def main():
    t = time.perf_counter()
    r = await asyncio.gather(
        buscar("pedidos", 0.3),
        buscar("clientes", 0.2),
        buscar("estoque", 0.1),
    )
    print(r, round(time.perf_counter() - t, 1))

asyncio.run(main())
# ['pedidos ok', 'clientes ok', 'estoque ok'] 0.3
```

Em sequência levaria 0,6 s. Em paralelo leva 0,3 s, o tempo da mais lenta. O resultado vem na ordem dos argumentos, não na ordem em que terminaram.

## Quando uma delas falha

Por padrão, a primeira exceção é lançada para quem chamou:

```python
try:
    await asyncio.gather(buscar("a", 0.1), buscar("b", 0.05, True))
except ValueError as e:
    print("erro:", e)
# erro: b falhou
```

Com `return_exceptions=True`, as exceções viram resultados e as outras chamadas continuam:

```python
await asyncio.gather(
    buscar("a", 0.1),
    buscar("b", 0.1, True),
    buscar("c", 0.1),
    return_exceptions=True,
)
# ['a ok', ValueError('b falhou'), 'c ok']
```

Depois você precisa checar cada item com `isinstance(item, Exception)`.

## Cuidado

`gather` só ajuda em trabalho que espera (rede, disco, banco com driver assíncrono). Em cálculo pesado de CPU não ganha nada, porque tudo roda numa única thread.

Exemplos executados no Python 3.12.
