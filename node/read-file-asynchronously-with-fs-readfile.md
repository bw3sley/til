---
title: "Ler um arquivo de forma assíncrona com fs.readFile"
author: "bw3sley"
slug: "read-file-asynchronously-with-fs-readfile"
tags:
  - node
  - filesystem
created_at: "2023-06-02"

---

# Ler um arquivo de forma assíncrona com fs.readFile

`fs.readFile` lê o arquivo de forma assíncrona e chama a função informada com o erro ou o conteúdo. Ao informar `utf8`, o conteúdo é retornado como string.

```js
const fs = require("node:fs");

fs.readFile("notes.txt", "utf8", (error, content) => {
  if (error) {
    console.error("Erro ao ler o arquivo:", error.message);
    return;
  }

  console.log(content);
});
```

Nesse exemplo, `notes.txt` é procurado em relação ao diretório de trabalho do processo.
