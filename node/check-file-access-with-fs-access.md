---
title: "Verificar um caminho com fs.access"
author: "bw3sley"
slug: "check-file-access-with-fs-access"
tags:
  - node
  - filesystem
created_at: "2022-10-26"

---

# Verificar um caminho com fs.access

`fs.access` verifica um caminho de forma assíncrona. Por padrão, usa `F_OK` para verificar sua existência; outros erros também podem impedir a verificação.

```js
const fs = require("node:fs");

fs.access("notes.txt", (error) => {
  if (error) {
    console.error("Não foi possível acessar o caminho:", error.message);
    return;
  }

  console.log("O caminho existe.");
});
```

Se a intenção for ler ou gravar o arquivo em seguida, faça a operação diretamente e trate o erro: o arquivo pode mudar entre a verificação e o uso.
