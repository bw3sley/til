---
title: "Escolher o nível de isolamento de uma transação"
author: "bw3sley"
slug: "choose-transaction-isolation-levels"
tags:
  - mssql
  - transacoes
  - isolamento
created_at: "2024-12-09"

---

# Escolher o nível de isolamento de uma transação

O nível de isolamento define o que uma consulta enxerga quando outra transação ainda não terminou. Em um sistema de pedidos, isso decide se você lê um valor que pode ser desfeito.

## O cenário

A sessão A atualiza um pedido e **ainda não confirmou**:

```sql
-- sessão A
BEGIN TRAN;
UPDATE pedidos SET status = 'pago' WHERE id = 1;
-- sem COMMIT
```

A sessão B lê o mesmo pedido. O resultado depende do nível:

| Nível | O que a sessão B vê |
|---|---|
| `READ COMMITTED` (padrão) | espera a sessão A terminar |
| `READ UNCOMMITTED` | lê `pago`, mesmo sem confirmação (leitura suja) |
| `SNAPSHOT` | lê `pendente`, o último valor confirmado, sem esperar |

## Exemplos

```sql
-- sessão B
SET TRANSACTION ISOLATION LEVEL READ UNCOMMITTED;
SELECT status FROM pedidos WHERE id = 1;   -- pago (dado que pode ser desfeito)
```

```sql
-- sessão B
SET LOCK_TIMEOUT 2000;
SELECT status FROM pedidos WHERE id = 1;   -- READ COMMITTED
-- Msg 1222: Lock request time out period exceeded.
```

Sem o `LOCK_TIMEOUT`, ela esperaria indefinidamente.

Para usar `SNAPSHOT`, ative no banco antes:

```sql
ALTER DATABASE minha_loja SET ALLOW_SNAPSHOT_ISOLATION ON;

SET TRANSACTION ISOLATION LEVEL SNAPSHOT;
BEGIN TRAN;
SELECT status FROM pedidos WHERE id = 1;   -- pendente
COMMIT;
```

Se a sessão A fizer `ROLLBACK`, o valor continua `pendente`, e quem leu `pago` leu um dado que nunca existiu.

## Como escolher

- `READ COMMITTED`: bom padrão para a maioria das telas.
- `SNAPSHOT`: relatórios e consultas longas que não devem travar quem escreve.
- `READ UNCOMMITTED` (ou `WITH (NOLOCK)`): só quando um valor aproximado basta. Não use para dinheiro.

## Cuidado

O `SNAPSHOT` guarda versões das linhas no `tempdb`, o que tem custo. Se duas transações `SNAPSHOT` alterarem a mesma linha, a segunda falha e precisa ser repetida.

## Teste

Executado no SQL Server 2025 (LocalDB) com duas sessões do `sqlcmd` e um banco temporário: `READ UNCOMMITTED` leu `pago`, `SNAPSHOT` leu `pendente`, `READ COMMITTED` bloqueou e deu o erro 1222 com `LOCK_TIMEOUT`, e depois do `ROLLBACK` o valor era `pendente`. A opção `READ_COMMITTED_SNAPSHOT` e os conflitos de atualização do `SNAPSHOT` não foram testados.
