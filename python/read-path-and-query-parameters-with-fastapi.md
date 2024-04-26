---
title: "Receber parâmetros de rota e de consulta no FastAPI"
author: "bw3sley"
slug: "read-path-and-query-parameters-with-fastapi"
tags:
  - python
  - fastapi
  - api
created_at: "2024-04-26"

---

# Receber parâmetros de rota e de consulta no FastAPI

No FastAPI, os parâmetros da função viram parâmetros da requisição. O que aparece na URL (`/pedidos/{id}`) é parâmetro de **rota**. O resto (`?status=pago`) é parâmetro de **consulta** (*query*). O tipo declarado valida e converte o valor.

## Exemplo

```python
from enum import Enum
from fastapi import FastAPI, HTTPException, Query

app = FastAPI()

PEDIDOS = [
    {"id": 1, "cliente": "Ana", "status": "pago", "total": 120.5},
    {"id": 2, "cliente": "Bruno", "status": "pendente", "total": 80.0},
    {"id": 3, "cliente": "Carla", "status": "pago", "total": 300.0},
]

class Status(str, Enum):
    pago = "pago"
    pendente = "pendente"

@app.get("/pedidos")
def listar(
    status: Status | None = None,
    limite: int = Query(10, ge=1, le=50),
    min_total: float = 0,
):
    r = [p for p in PEDIDOS
         if (status is None or p["status"] == status) and p["total"] >= min_total]
    return r[:limite]

@app.get("/pedidos/{pedido_id}")
def detalhe(pedido_id: int):
    for p in PEDIDOS:
        if p["id"] == pedido_id:
            return p
    raise HTTPException(status_code=404, detail="Pedido não encontrado")
```

## Como o FastAPI decide o que é o quê

- O nome entre chaves no caminho (`{pedido_id}`) é parâmetro de rota.
- Os demais parâmetros da função são de consulta.
- Parâmetro com valor padrão (`= 0`, `= None`) é opcional. Sem padrão, é obrigatório.

## Testando as chamadas

O `TestClient` chama a aplicação sem subir um servidor:

```python
from fastapi.testclient import TestClient
c = TestClient(app)

c.get("/pedidos?status=pago&min_total=200").json()
# [{'id': 3, 'cliente': 'Carla', 'status': 'pago', 'total': 300.0}]

c.get("/pedidos?limite=1").json()
# [{'id': 1, 'cliente': 'Ana', 'status': 'pago', 'total': 120.5}]

c.get("/pedidos/2").json()
# {'id': 2, 'cliente': 'Bruno', 'status': 'pendente', 'total': 80.0}
```

## Validação automática: erro 422

```python
c.get("/pedidos/abc").status_code   # 422
c.get("/pedidos/abc").json()["detail"][0]["msg"]
# 'Input should be a valid integer, unable to parse string as an integer'

c.get("/pedidos?status=sumiu").json()["detail"][0]["msg"]
# "Input should be 'pago' or 'pendente'"

c.get("/pedidos?limite=100").json()["detail"][0]["msg"]
# 'Input should be less than or equal to 50'
```

Você não escreveu nenhum `if` para isso. O `int`, o `Enum` e o `Query(ge=1, le=50)` já definem as regras. A resposta indica onde o erro aconteceu (`loc`: `['path', 'pedido_id']` ou `['query', 'limite']`).

## Erro de negócio: 404

```python
c.get("/pedidos/99").status_code   # 404
c.get("/pedidos/99").json()        # {'detail': 'Pedido não encontrado'}
```

`HTTPException` interrompe a função e devolve o status escolhido.

## Rodar de verdade

```bash
pip install fastapi uvicorn
uvicorn main:app --reload
```

A documentação interativa (gerada a partir dos tipos) fica em `http://127.0.0.1:8000/docs`.

Executado com FastAPI 0.170 e Python 3.12 pelo `TestClient`. O servidor com `uvicorn` não foi executado.
