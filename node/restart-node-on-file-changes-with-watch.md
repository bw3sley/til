---
title: "Reiniciar o Node ao salvar arquivos com --watch"
author: "bw3sley"
slug: "restart-node-on-file-changes-with-watch"
tags:
  - node
  - cli
created_at: "2022-12-07"

---

# Reiniciar o Node ao salvar arquivos com --watch

A flag `--watch` reinicia o processo sempre que o arquivo de entrada ou os módulos importados por ele mudam, sem precisar de `nodemon`. Ela chegou ao Node.js 18.11 como recurso experimental.

```bash
node --watch index.js
```

Ao rodar, o Node executa o arquivo e continua aguardando alterações:

```text
rodou true
Completed running 'index.js'. Waiting for file changes before restarting...
```

Para observar também outras pastas, use `--watch-path`:

```bash
node --watch-path=./src index.js
```

A flag exige um arquivo como argumento e não funciona com `--eval`, `--check` nem com o REPL.
