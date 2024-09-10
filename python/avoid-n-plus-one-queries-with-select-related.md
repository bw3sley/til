---
title: "Evitar consultas N+1 no Django com `select_related` e `prefetch_related`"
author: "bw3sley"
slug: "avoid-n-plus-one-queries-with-select-related"
tags:
  - python
  - django
  - orm
  - performance
created_at: "2024-09-10"

---

# Evitar consultas N+1 no Django com `select_related` e `prefetch_related`

O ORM do Django busca as relações **só quando você as lê**. Em um laço, isso vira uma consulta por linha: o problema "N+1".

## Modelos de exemplo

```python
class Cliente(models.Model):
    nome = models.CharField(max_length=50)

class Pedido(models.Model):
    cliente = models.ForeignKey(Cliente, on_delete=models.CASCADE, related_name="pedidos")
    total = models.DecimalField(max_digits=8, decimal_places=2)

class Item(models.Model):
    pedido = models.ForeignKey(Pedido, on_delete=models.CASCADE, related_name="itens")
    produto = models.CharField(max_length=20)
```

## O problema

Com 3 clientes e 6 pedidos:

```python
[p.cliente.nome for p in Pedido.objects.all()]
# 7 consultas: 1 para os pedidos + 1 por pedido para o cliente
```

## `select_related`: uma consulta com JOIN

Para `ForeignKey` e `OneToOne` (a relação que aponta **para um**):

```python
[p.cliente.nome for p in Pedido.objects.select_related("cliente")]
# 1 consulta
```

O SQL gerado traz o `INNER JOIN` e já devolve as colunas do cliente:

```sql
SELECT pedido.id, pedido.cliente_id, pedido.total, cliente.id, cliente.nome
FROM pedido INNER JOIN cliente ON (pedido.cliente_id = cliente.id)
```

## `prefetch_related`: uma consulta extra por relação

Para a relação que aponta **para muitos** (a reversa do `ForeignKey`, como `pedido.itens`):

```python
[[i.produto for i in p.itens.all()] for p in Pedido.objects.prefetch_related("itens")]
# 2 consultas: uma para os pedidos e uma para todos os itens (WHERE pedido_id IN (...))
```

Sem o `prefetch_related`, o mesmo código fez 7 consultas.

## Qual usar?

- `select_related` é para relação com **um** objeto. Faz um JOIN.
- `prefetch_related` é para relação com **vários** objetos. Faz uma consulta separada e junta em Python.
- Usar `select_related("pedidos")` em uma relação reversa dá `FieldError: Invalid field name(s) given in select_related`.

## Cuidados

- Descubra o problema medindo: `django.test.utils.CaptureQueriesContext` conta as consultas, e o `django-debug-toolbar` mostra na tela.
- `select_related("cliente")` traz **todas** as colunas do cliente. Combine com `.only("total", "cliente__nome")` se a tabela for larga.
- Não coloque `select_related` por garantia: em consultas que não leem a relação, ele só adiciona um JOIN.

Executado no Django 6.1.4 com SQLite em memória.
