---
title: "Casar formatos de dados com `match` (pattern matching)"
author: "bw3sley"
slug: "match-data-shapes-with-structural-pattern-matching"
tags:
  - python
  - match
  - pattern-matching
created_at: "2023-04-10"

---

# Casar formatos de dados com `match` (pattern matching)

O `match` do Python (3.10+) compara a **forma** de um dado e já extrai os valores. É mais que um `switch`.

## Eventos de pedido (dicionários)

```python
def tratar(evento):
    match evento:
        case {"tipo": "pedido_criado", "id": id_, "total": total} if total > 1000:
            return f"pedido {id_} grande: {total}"
        case {"tipo": "pedido_criado", "id": id_}:
            return f"pedido {id_} criado"
        case {"tipo": "pedido_cancelado", "motivo": motivo}:
            return f"cancelado: {motivo}"
        case {"tipo": tipo}:
            return f"tipo desconhecido: {tipo}"
        case _:
            return "evento inválido"

tratar({"tipo": "pedido_criado", "id": 1, "total": 1500})  # 'pedido 1 grande: 1500'
tratar({"tipo": "pedido_criado", "id": 2, "total": 50})    # 'pedido 2 criado'
tratar({"tipo": "pedido_cancelado", "motivo": "sem estoque"})  # 'cancelado: sem estoque'
tratar({"tipo": "x"})                                      # 'tipo desconhecido: x'
tratar({})                                                 # 'evento inválido'
```

- Cada `case` descreve a forma que o dado precisa ter e já captura variáveis (`id_`, `total`).
- O `if` depois do padrão é uma **guarda**: o `case` só vale se ela for verdadeira.
- A ordem importa: o primeiro que casar vence.
- `_` casa com qualquer coisa e funciona como o `default`.

## Listas e sequências

```python
def rota(comando):
    match comando.split():
        case ["listar"]:
            return "lista tudo"
        case ["listar", status]:
            return f"lista {status}"
        case ["remover", *ids]:
            return f"remove {ids}"
        case _:
            return "?"

rota("listar")          # 'lista tudo'
rota("listar pago")     # 'lista pago'
rota("remover 1 2 3")   # "remove ['1', '2', '3']"
```

## Armadilha: nome simples captura, não compara

```python
class Status:
    PAGO = "pago"

def s(valor):
    match valor:
        case Status.PAGO:      # com ponto: compara com o valor
            return "ok constante"
        case outro:            # sem ponto: captura qualquer coisa
            return f"captura {outro}"

s("pago")  # 'ok constante'
s("x")     # 'captura x'
```

Escrever `case PAGO:` (sem o ponto) criaria uma variável nova que casa com tudo. Para comparar com constante, use `Status.PAGO` ou um literal.

Exemplos executados no Python 3.12.
