---
title: "Escrever no terminal com process.stdout.write"
author: "bw3sley"
slug: "write-terminal-output-with-stdout"
tags:
  - node
  - terminal
created_at: "2023-06-01"

---

# Escrever no terminal com process.stdout.write

`process.stdout.write` escreve na saída padrão sem acrescentar uma quebra de linha. Inclua `\n` quando quiser terminar a linha.

```js
process.stdout.write("Olá, ");
process.stdout.write("mundo!\n");
// Olá, mundo!
```
