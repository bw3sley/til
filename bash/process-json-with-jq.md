---
title: "Ler e filtrar JSON no terminal com `jq`"
author: "bw3sley"
slug: "process-json-with-jq"
tags:
  - bash
  - json
  - jq
created_at: "2024-04-18"

---

# Ler e filtrar JSON no terminal com `jq`

`jq` é um filtro para JSON na linha de comando, como o `grep` e o `awk` são para texto. Serve para inspecionar respostas de API sem abrir um script.

## Arquivo de exemplo

```json
{"pedidos":[
  {"id":1,"cliente":{"nome":"Ana","cidade":"Recife"},"total":120.5,
   "itens":[{"sku":"A1","qtd":2},{"sku":"B2","qtd":1}]},
  {"id":2,"cliente":{"nome":"Bruno","cidade":null},"total":80,"itens":[]},
  {"id":3,"cliente":{"nome":"Carla","cidade":"Natal"},"total":300,
   "itens":[{"sku":"A1","qtd":5}]}
]}
```

## Navegar

```bash
jq '.pedidos[0].cliente.nome' pedidos.json
# "Ana"

jq -r '.pedidos[].cliente.nome' pedidos.json
# Ana
# Bruno
# Carla
```

`.[]` percorre cada elemento do array. A flag `-r` imprime o texto cru, sem as aspas.

## Filtrar com `select`

```bash
jq -c '.pedidos[] | select(.total > 100) | {id, total}' pedidos.json
# {"id":1,"total":120.5}
# {"id":3,"total":300}
```

`-c` imprime cada resultado em uma linha só. `{id, total}` monta um objeto novo só com esses campos.

## Somar e contar

```bash
jq '[.pedidos[].total] | add' pedidos.json
# 500.5

jq '.pedidos | length' pedidos.json
# 3
```

## Agrupar itens

```bash
jq -c '[.pedidos[].itens[]] | group_by(.sku) | map({sku: .[0].sku, qtd: (map(.qtd) | add)})' pedidos.json
# [{"sku":"A1","qtd":7},{"sku":"B2","qtd":1}]
```

## Gerar CSV

```bash
jq -r '.pedidos[] | [.id, .cliente.nome, .total] | @csv' pedidos.json
# 1,"Ana",120.5
# 2,"Bruno",80
# 3,"Carla",300
```

## Valor padrão para `null`

O operador `//` troca `null` por outro valor:

```bash
jq '.pedidos[] | .cliente.cidade // "sem cidade"' pedidos.json
# "Recife"
# "sem cidade"
# "Natal"
```

## Erros e código de saída

```bash
echo 'nao json' | jq .
# jq: parse error: Invalid numeric literal at line 1, column 4
echo $?   # 5

jq -e '.pedidos[] | select(.id == 9)' pedidos.json
echo $?   # 4
```

Com `-e`, o `jq` sai com código `4` quando não há resultado. Isso permite usá-lo em `if` dentro de scripts.

## Uso com API

```bash
curl -s https://api.exemplo.com/pedidos | jq -r '.[] | .id'
```

Executado com `jq` 1.7.1 (em container Alpine). O exemplo com `curl` é ilustrativo e não foi executado.
