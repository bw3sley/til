---
title: "Listar entradas de uma pasta com fs.readdir"
author: "bw3sley"
slug: "list-directory-entries-with-fs-readdir"
tags:
  - node
  - filesystem
created_at: "2022-10-27"

---

# Listar entradas de uma pasta com fs.readdir

`fs.readdir` lê uma pasta de forma assíncrona e retorna os nomes das entradas, que podem incluir arquivos e subpastas.

```js
const fs = require("node:fs");

fs.readdir("./notes", (error, entries) => {
  if (error) {
    console.error("Erro ao ler a pasta:", error.message);
    return;
  }

  console.log(entries);
});
```
