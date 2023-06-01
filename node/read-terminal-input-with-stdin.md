---
title: "Ler uma linha do terminal com stdin e readline"
author: "bw3sley"
slug: "read-terminal-input-with-stdin"
tags:
  - node
  - terminal
created_at: "2023-06-01"

---

# Ler uma linha do terminal com stdin e readline

O módulo `readline` usa `process.stdin` para receber uma linha digitada. Depois de processar a resposta, feche a interface.

```js
const readline = require("node:readline");
const terminal = readline.createInterface({
  input: process.stdin,
  output: process.stdout,
});

terminal.question("Qual é o seu nome? ", (name) => {
  console.log(`Olá, ${name}!`);
  terminal.close();
});
```
