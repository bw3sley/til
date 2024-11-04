---
title: "Proteger relacionamentos com `FOREIGN KEY` e `ON DELETE`"
author: "bw3sley"
slug: "protect-references-with-foreign-key-and-on-delete"
tags:
  - sql
  - foreign-key
  - integridade
created_at: "2024-11-04"

---

# Proteger relacionamentos com `FOREIGN KEY` e `ON DELETE`

Uma `FOREIGN KEY` obriga a coluna a apontar para uma linha que existe em outra tabela. Assim, ninguém cria um pedido de um cliente que não existe.

## Criando a chave

```sql
CREATE TABLE clientes (
  id   INT PRIMARY KEY,
  nome VARCHAR(50)
);

CREATE TABLE pedidos (
  id         INT PRIMARY KEY,
  cliente_id INT NOT NULL,
  total      DECIMAL(10,2),
  FOREIGN KEY (cliente_id) REFERENCES clientes (id)
);
```

```sql
INSERT INTO pedidos VALUES (1, 99, 50); -- cliente 99 não existe
-- erro: violação da chave estrangeira
```

## O que acontece ao apagar o cliente

Por padrão, o banco **recusa** apagar um cliente que ainda tem pedidos. Você escolhe outro comportamento com `ON DELETE`:

| Opção | Efeito ao apagar o cliente |
|---|---|
| (padrão) `NO ACTION` | bloqueia o `DELETE` |
| `CASCADE` | apaga também os pedidos dele |
| `SET NULL` | deixa `cliente_id` como `NULL` (a coluna precisa aceitar nulo) |

```sql
FOREIGN KEY (cliente_id) REFERENCES clientes (id) ON DELETE CASCADE
```

```sql
DELETE FROM clientes WHERE id = 1;
-- os pedidos do cliente 1 somem junto
```

## Quando usar cada um

- `CASCADE` serve para dados que só fazem sentido com o "pai", como itens de um pedido.
- Para pedidos e notas fiscais, prefira o padrão: apagar um cliente não deveria apagar o histórico de vendas.
- `SET NULL` combina com relações opcionais, como um vendedor responsável que saiu da empresa.

## Cuidados

- Crie um índice na coluna da chave estrangeira. Sem ele, apagar o pai obriga o banco a varrer a tabela filha.
- No SQLite as chaves estrangeiras vêm **desligadas**: é preciso rodar `PRAGMA foreign_keys = ON` em cada conexão.

## Teste

Executado no SQLite 3 via Python: o `INSERT` com cliente inexistente falhou com `FOREIGN KEY constraint failed`; apagar um cliente com notas sem `CASCADE` falhou do mesmo jeito; com `ON DELETE CASCADE` os pedidos do cliente foram apagados; com `ON DELETE SET NULL` a coluna ficou `NULL`; sem o `PRAGMA`, o SQLite aceitou uma linha órfã. A sintaxe é padrão do SQL, mas não foi executada em MySQL, PostgreSQL ou SQL Server.
