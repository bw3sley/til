---
title: "Percorrer listas em paralelo sem perder itens com `zip(strict=True)`"
author: "bw3sley"
slug: "iterate-pairs-with-zip-strict"
tags:
  - python
  - iteration
  - errors
created_at: "2024-07-18"

---

# Percorrer listas em paralelo sem perder itens com `zip(strict=True)`

O `zip` junta duas listas posição a posição. Se uma for menor, ele **para em silêncio** quando a menor acaba, e os itens que sobram são descartados. O `strict=True` (Python 3.10) transforma essa situação em erro.

## O problema

```python
ids = [1, 2, 3]
clientes = ["Ana", "Bruno"]

list(zip(ids, clientes))
# [(1, 'Ana'), (2, 'Bruno')]
```

O pedido `3` desapareceu. Nenhum erro, nenhum aviso. Se isso acontece em uma importação, você só descobre quando o relatório não fecha.

## Com `strict=True`

```python
list(zip(ids, clientes, strict=True))
# ValueError: zip() argument 2 is shorter than argument 1
```

O erro diz **qual** argumento é mais curto. Quando as listas têm o mesmo tamanho, nada muda:

```python
list(zip([1, 2], ["a", "b"], strict=True))
# [(1, 'a'), (2, 'b')]
```

## Montar dicionários

```python
nomes = ["Ana", "Bruno"]
totais = [120.5, 80.0]

dict(zip(nomes, totais, strict=True))
# {'Ana': 120.5, 'Bruno': 80.0}

dict(zip(nomes, [1], strict=True))
# ValueError: zip() argument 2 is shorter than argument 1
```

## Quando as listas têm tamanhos diferentes de propósito

Use `itertools.zip_longest` e escolha o valor de preenchimento:

```python
from itertools import zip_longest

list(zip_longest(ids, clientes, fillvalue="?"))
# [(1, 'Ana'), (2, 'Bruno'), (3, '?')]
```

## Quando usar `strict=True`

- As colunas de um CSV que você leu separadamente.
- Parâmetros e valores de uma consulta SQL.
- Cabeçalhos e linhas de uma planilha.
- Qualquer lugar em que o tamanho diferente seja sinal de bug.

## Cuidados

- Com `strict=True`, o erro só acontece quando o `zip` é consumido até o fim. Se você sair do laço antes, não verá o erro.
- Só existe no Python 3.10 ou mais novo.

Executado no Python 3.12.
