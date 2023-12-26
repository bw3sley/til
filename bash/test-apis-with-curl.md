---
title: "Testar APIs pelo terminal com `curl`"
author: "bw3sley"
slug: "test-apis-with-curl"
tags:
  - bash
  - curl
  - http
created_at: "2023-12-25"

---

# Testar APIs pelo terminal com `curl`

O `curl` faz requisições HTTP direto do terminal. É a forma mais rápida de testar uma API sem abrir outro programa.

## GET simples

```bash
curl http://localhost:3999/pedidos/7
# {"id":7,"status":"pago"}
```

## Ver o status e os cabeçalhos: `-i`

```bash
curl -i http://localhost:3999/pedidos/7
# HTTP/1.1 200 OK
# Content-Type: application/json
# Date: ...
# Connection: keep-alive
#
# {"id":7,"status":"pago"}
```

## Enviar JSON (POST)

```bash
curl -X POST http://localhost:3999/pedidos   -H "Content-Type: application/json"   -H "Authorization: Bearer meu-token"   -d '{"cliente":"Ana","total":120}'
# {"id":7,"recebido":{"cliente":"Ana","total":120},"auth":"Bearer meu-token"}
```

- `-X` define o método.
- `-H` adiciona um cabeçalho (repita para vários).
- `-d` envia o corpo.

## Só o código de status

```bash
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:3999/nada
# 404
```

`-s` silencia a barra de progresso, `-o /dev/null` descarta o corpo e `-w` imprime o formato que você pedir.

## Falhar em erro HTTP: `-f`

Por padrão, o `curl` considera sucesso qualquer resposta, até 404 e 500. Com `-f`, o erro vira código de saída diferente de zero, útil em scripts:

```bash
curl -sf http://localhost:3999/nada
echo "exit=$?"
# exit=22
```

## Seguir redirecionamentos

```bash
curl -L http://exemplo.com/antiga
```

## Cuidados

- Não deixe tokens reais no histórico do terminal nem em scripts versionados. Use variáveis de ambiente: `-H "Authorization: Bearer $TOKEN"`.
- No Windows, aspas simples no PowerShell funcionam diferente do Bash. Para JSON, use um arquivo: `-d @pedido.json`.

Exemplos executados contra um servidor Node local, no `curl` 8.
