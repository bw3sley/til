---
title: "Testar com `pytest`: `fixture` e `parametrize`"
author: "bw3sley"
slug: "test-with-pytest-fixtures-and-parametrize"
tags:
  - python
  - pytest
  - testing
created_at: "2023-04-25"

---

# Testar com `pytest`: `fixture` e `parametrize`

O `pytest` roda funções `test_*` com `assert` simples. Duas ferramentas evitam repetição: `fixture` (dado preparado) e `parametrize` (vários casos).

## Função a testar

```python
# desconto.py
def aplicar_desconto(total, cupom):
    if total < 0:
        raise ValueError("total negativo")
    descontos = {"DEZ": 0.10, "VINTE": 0.20}
    return round(total * (1 - descontos.get(cupom, 0)), 2)
```

## Testes

```python
# test_desconto.py
import pytest
from desconto import aplicar_desconto

@pytest.fixture
def total_base():
    return 200.0

def test_sem_cupom(total_base):
    assert aplicar_desconto(total_base, None) == 200.0

@pytest.mark.parametrize("cupom, esperado", [
    ("DEZ", 180.0),
    ("VINTE", 160.0),
    ("INVALIDO", 200.0),
])
def test_cupons(total_base, cupom, esperado):
    assert aplicar_desconto(total_base, cupom) == esperado

def test_total_negativo():
    with pytest.raises(ValueError, match="negativo"):
        aplicar_desconto(-1, "DEZ")
```

- Um teste recebe a `fixture` só por pedir o nome dela como argumento.
- `parametrize` cria um teste para cada linha da lista, com nome próprio.
- `pytest.raises` confirma que o erro certo foi lançado, e `match` confere a mensagem.

## Rodar

```bash
pytest -v
```

```text
test_desconto.py::test_sem_cupom PASSED
test_desconto.py::test_cupons[DEZ-180.0] PASSED
test_desconto.py::test_cupons[VINTE-160.0] PASSED
test_desconto.py::test_cupons[INVALIDO-200.0] PASSED
test_desconto.py::test_total_negativo PASSED
5 passed
```

Se um caso falhar, o nome mostra qual cupom quebrou, sem precisar procurar.

Exemplos executados com pytest 9 e Python 3.12.
