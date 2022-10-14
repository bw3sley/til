---
title: "Escrever um arquivo de forma assíncrona com fs.writeFile"
author: "bw3sley"
slug: "write-file-asynchronously-with-fs-writefile"
tags:
  - node
  - filesystem
created_at: "2022-10-14"

---

# Escrever um arquivo de forma assíncrona com fs.writeFile

`fs.writeFile` grava os dados de forma assíncrona e informa erros na função de retorno.

```js
const fs = require("node:fs");

fs.writeFile("notes.txt", "Olá, Node.js!", "utf8", (error) => {
  if (error) {
    console.error("Erro ao gravar:", error.message);
    return;
  }
  console.log("Arquivo salvo");
});
```

Por padrão, se o arquivo já existir, seu conteúdo será substituído.
