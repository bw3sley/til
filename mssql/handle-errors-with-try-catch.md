---
title: "Tratar erros com `TRY...CATCH` no SQL Server"
author: "bw3sley"
slug: "handle-errors-with-try-catch"
tags:
  - mssql
  - sql
  - error-handling
  - transaction
created_at: "2024-08-08"

---

# Tratar erros com `TRY...CATCH` no SQL Server

`BEGIN TRY ... END TRY BEGIN CATCH ... END CATCH` captura o erro e deixa o lote continuar. Dentro do `CATCH` existem funções que descrevem o que aconteceu.

## Exemplo: capturar uma chave duplicada

```sql
CREATE TABLE #pedidos (id INT PRIMARY KEY, total DECIMAL(10,2) CHECK (total >= 0));

BEGIN TRY
  INSERT #pedidos VALUES (1, 100);
  INSERT #pedidos VALUES (1, 50);   -- id repetido
END TRY
BEGIN CATCH
  SELECT ERROR_NUMBER() AS numero, ERROR_SEVERITY() AS gravidade, ERROR_MESSAGE() AS mensagem;
END CATCH;
```

Resultado: número `2627` ("Violation of PRIMARY KEY constraint ... The duplicate key value is (1)."), gravidade 14.

Outras funções úteis: `ERROR_LINE()`, `ERROR_PROCEDURE()` e `ERROR_STATE()`.

## Com transação

```sql
SET XACT_ABORT ON;

BEGIN TRY
  BEGIN TRAN;
  INSERT #pedidos VALUES (2, 80);
  INSERT #pedidos VALUES (3, -5);   -- viola o CHECK (erro 547)
  COMMIT;
END TRY
BEGIN CATCH
  IF XACT_STATE() <> 0 ROLLBACK;
  THROW;                            -- devolve o erro original
END CATCH;
```

Como o segundo `INSERT` falha, o pedido `2` também é desfeito: depois do bloco, a tabela continua com **1 linha**.

- `XACT_STATE()` é `0` sem transação, `1` com transação que pode ser confirmada e `-1` com transação condenada (só dá para fazer `ROLLBACK`).
- `THROW;` sem argumentos, dentro do `CATCH`, relança o erro original (por exemplo o 2627). Prefira esse ao antigo `RAISERROR`.

## Erro próprio

```sql
BEGIN TRY
  THROW 50001, 'Pedido sem itens', 1;
END TRY
BEGIN CATCH
  SELECT ERROR_NUMBER() AS numero, ERROR_MESSAGE() AS mensagem;  -- 50001, Pedido sem itens
END CATCH;
```

O número do `THROW` deve ser maior ou igual a 50000.

## Cuidados

- Erros de compilação no mesmo lote **não** são capturados. Um `SELECT` em tabela inexistente (erro 208, "Invalid object name") na mesma execução escapa do `CATCH`.
- Erros de gravidade 20 ou mais, que encerram a conexão, também não.
- As funções `ERROR_*` só têm valor dentro do `CATCH`. Fora dele, retornam `NULL`.

Executado no SQL Server 2025 (LocalDB), incluindo o erro 208 fora do `CATCH`.
