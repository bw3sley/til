---
title: "Marcar métodos sobrescritos com `typing.override`"
author: "bw3sley"
slug: "check-overridden-methods-with-typing-override"
tags:
  - python
  - typing
  - inheritance
created_at: "2024-10-08"

---

# Marcar métodos sobrescritos com `typing.override`

O decorador `@override`, do módulo `typing` (Python 3.12), diz que um método existe para **sobrescrever** o da classe pai. Um verificador de tipos, como o `mypy` ou o `pyright`, usa essa marca para avisar quando o método não existe mais na classe pai (por exemplo, depois de um erro de digitação ou de uma renomeação).

## Exemplo

```python
from typing import override

class Base:
    def calcular(self, total): return total

class Frete(Base):
    @override
    def calcular(self, total): return total * 0.9

Frete().calcular(100)   # 90.0
Frete.calcular.__override__   # True
```

## O que acontece com o erro de digitação

```python
class Errada(Base):
    @override
    def calcul(self, total): return total

Errada().calcul(1)   # 1  (roda sem erro!)
```

Em tempo de execução, o Python **não** reclama. O decorador só marca a função com `__override__ = True`. Quem reclama é o verificador de tipos, que informa que `calcul` não sobrescreve nada na classe base.

## Por que usar

- Se alguém renomear `calcular` na classe pai, as filhas com `@override` passam a ser sinalizadas.
- O leitor entende de cara que aquele método é uma redefinição, não um método novo.

## Cuidados

- Sem um verificador de tipos no CI, `@override` é só documentação.
- Para versões do Python anteriores à 3.12, o pacote `typing_extensions` traz o mesmo `override`.
- É o equivalente do `override` do TypeScript, que o compilador exige.

Executado no Python 3.12. O aviso do verificador de tipos descrito acima não foi executado (nenhum `mypy` ou `pyright` foi rodado).
