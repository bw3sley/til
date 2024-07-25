---
title: "Validar o corpo da requisição com Pydantic no FastAPI"
author: "bw3sley"
slug: "validate-request-bodies-with-pydantic-in-fastapi"
tags:
  - python
  - fastapi
  - pydantic
created_at: "2024-07-23"

---

# Validar o corpo da requisição com Pydantic no FastAPI

No FastAPI, um parâmetro com tipo `BaseModel` do Pydantic vira o **corpo JSON** da requisição. O modelo valida os campos, converte os tipos e gera mensagens de erro, sem código extra.

## O modelo de entrada

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field, field_validator

class ItemIn(BaseModel):
    sku: str = Field(min_length=2)
    qtd: int = Field(gt=0)

class PedidoIn(BaseModel):
    cliente: str = Field(min_length=2, max_length=60)
    email: str = Field(pattern=r"^[^@\s]+@[^@\s]+\.[^@\s]+$")
    itens: list[ItemIn] = Field(min_length=1)
    cupom: str | None = None

    @field_validator("cliente")
    @classmethod
    def limpa_nome(cls, v: str) -> str:
        return v.strip().title()
```

- `Field(...)` define as regras de cada campo (`min_length`, `gt`, `pattern`).
- Um campo sem valor padrão é **obrigatório**. `cupom` tem padrão `None`, então é opcional.
- O `field_validator` roda uma função própria. Aqui, ela limpa o nome.

## O modelo de saída

```python
class PedidoOut(BaseModel):
    id: int
    cliente: str
    total_itens: int

app = FastAPI()

@app.post("/pedidos", status_code=201, response_model=PedidoOut)
def criar(pedido: PedidoIn):
    return {
        "id": 1,
        "cliente": pedido.cliente,
        "total_itens": sum(i.qtd for i in pedido.itens),
        "email": pedido.email,   # não está em PedidoOut
    }
```

O `response_model` filtra a resposta. O `email` foi devolvido pela função, mas **não** sai na resposta, porque o `PedidoOut` não o declara.

## Requisição válida

```python
from fastapi.testclient import TestClient
c = TestClient(app)

r = c.post("/pedidos", json={
    "cliente": "  ana souza ",
    "email": "ana@loja.com",
    "itens": [{"sku": "A1", "qtd": 2}, {"sku": "B2", "qtd": 1}],
})
r.status_code  # 201
r.json()       # {'id': 1, 'cliente': 'Ana Souza', 'total_itens': 3}
```

O nome chegou como `"  ana souza "` e saiu como `"Ana Souza"` por causa do validador.

## Requisição inválida

```python
r = c.post("/pedidos", json={
    "cliente": "A",
    "email": "ana",
    "itens": [{"sku": "A1", "qtd": 0}],
})
r.status_code  # 422
for e in r.json()["detail"]:
    print(e["loc"], "-", e["msg"])
# ['body', 'cliente'] - String should have at least 2 characters
# ['body', 'email'] - String should match pattern '^[^@\s]+@[^@\s]+\.[^@\s]+$'
# ['body', 'itens', 0, 'qtd'] - Input should be greater than 0
```

Todos os erros voltam de uma vez, com o caminho exato (`['body', 'itens', 0, 'qtd']` indica o campo `qtd` do primeiro item).

## Outros erros

```python
# lista vazia
# ['body', 'itens'] - List should have at least 1 item after validation, not 0

# campos que faltam
c.post("/pedidos", json={"cliente": "Ana"})
# [(['body', 'email'], 'missing'), (['body', 'itens'], 'missing')]

# corpo que não é JSON
c.post("/pedidos", content="nao json", headers={"content-type": "application/json"})
# 422, tipo do erro: json_invalid
```

## Documentação automática

Os modelos viram o esquema da API em `/docs` e `/openapi.json`. Por exemplo, `qtd` aparece como `{"type": "integer", "exclusiveMinimum": 0}`. Você descreve as regras uma vez, e a validação e a documentação nascem juntas.

Executado com FastAPI 0.170, Pydantic 2.14 e Python 3.12, pelo `TestClient`.
