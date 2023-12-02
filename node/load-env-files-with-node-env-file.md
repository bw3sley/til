---
title: "Carregar arquivos `.env` com `node --env-file`"
author: "bw3sley"
slug: "load-env-files-with-node-env-file"
tags:
  - node
  - environment
  - cli
created_at: "2023-12-01"

---

# Carregar arquivos `.env` com `node --env-file`

O Node lê um arquivo `.env` sozinho com a flag `--env-file`, sem precisar do pacote `dotenv`.

## Arquivo `.env`

```text
PORT=4000
DB_URL="postgres://localhost/loja"
# comentários são ignorados
```

## Usar

```js
// app.js
console.log(process.env.PORT, process.env.DB_URL);
```

```bash
node --env-file=.env app.js
# 4000 postgres://localhost/loja
```

As variáveis do arquivo aparecem em `process.env`. Aspas ao redor do valor são removidas.

## A variável do sistema ganha

Se a variável já existe no ambiente, o valor do arquivo **não** a sobrescreve:

```bash
PORT=9000 node --env-file=.env app.js
# 9000 postgres://localhost/loja
```

Isso permite que o servidor de produção defina a `PORT` e o `.env` sirva só de padrão.

## Vários arquivos

```bash
node --env-file=.env --env-file=.env.local app.js
```

Arquivos mais à direita sobrescrevem os anteriores.

## Cuidados

- A flag vem **antes** do arquivo do script. Depois do nome do script, o Node a trata como argumento do seu programa.
- Se o arquivo não existir, o Node para com erro:

```bash
node --env-file=nao-existe.env app.js
# node.exe: nao-existe.env: not found
```

- Não coloque o `.env` no Git. Adicione-o ao `.gitignore`.

Exemplos executados no Node. A flag chegou ao Node 20.6.
