---
title: "Ler argumentos da linha de comando com process.argv"
author: "bw3sley"
slug: "read-command-line-arguments-with-process-argv"
tags:
  - node
  - terminal
created_at: "2022-10-13"

---

# Ler argumentos da linha de comando com process.argv

`process.argv` contém o executável do Node.js, o caminho do script e, a partir do índice 2, os argumentos passados ao executá-lo.

```js
// show-file.js
const filename = process.argv[2];
console.log(filename);
```

Ao executar `node show-file.js notes.txt`, a saída é `notes.txt`. Sem esse argumento, o valor é `undefined`.
