---
title: "Isolar testes com `monkeypatch` e `tmp_path` do pytest"
author: "bw3sley"
slug: "fake-environment-and-files-with-pytest-monkeypatch-and-tmp-path"
tags:
  - python
  - pytest
  - testes
created_at: "2024-12-20"

---

# Isolar testes com `monkeypatch` e `tmp_path` do pytest

Dois recursos do pytest evitam que o teste dependa do seu computador: `monkeypatch` troca variáveis de ambiente e atributos **só durante o teste**, e `tmp_path` entrega uma pasta temporária.

## Código testado

```python
import json, os

def url_da_api():
    return os.environ["API_URL"]

def ler_pedidos(pasta):
    with open(os.path.join(pasta, "pedidos.json"), encoding="utf-8") as f:
        return json.load(f)
```

## Variáveis de ambiente

```python
import pytest

def test_url(monkeypatch):
    monkeypatch.setenv("API_URL", "http://teste")
    assert url_da_api() == "http://teste"

def test_sem_url(monkeypatch):
    monkeypatch.delenv("API_URL", raising=False)
    with pytest.raises(KeyError):
        url_da_api()
```

Sem o `raising=False`, o `delenv` falharia se a variável não existisse.

## Arquivos com `tmp_path`

```python
def test_ler_pedidos(tmp_path):
    (tmp_path / "pedidos.json").write_text('[{"id": 1}]', encoding="utf-8")
    assert ler_pedidos(tmp_path) == [{"id": 1}]
```

`tmp_path` é um `pathlib.Path` de uma pasta nova para cada teste, apagada depois pelo pytest. Você não suja o disco nem um teste interfere em outro.

## Trocando um método

```python
class Api:
    def buscar(self):
        raise RuntimeError("rede")

def test_com_api_falsa(monkeypatch):
    monkeypatch.setattr(Api, "buscar", lambda self: {"ok": True})
    assert Api().buscar() == {"ok": True}
```

## Tudo volta ao normal

Ao fim de cada teste o `monkeypatch` desfaz as mudanças. Um teste seguinte pode confirmar:

```python
def test_depois():
    assert "API_URL" not in os.environ
    with pytest.raises(RuntimeError):
        Api().buscar()
```

## Cuidado

Troque o objeto no lugar **onde ele é usado**. Se o módulo fez `from x import buscar`, faça o `setattr` no módulo que importou, não no original.

## Executado

Executado com pytest: os cinco testes acima passaram, incluindo o que confirma que o ambiente e o método original voltam ao normal.
