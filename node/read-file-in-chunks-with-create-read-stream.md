---
title: "Ler um arquivo em partes com createReadStream"
author: "bw3sley"
slug: "read-file-in-chunks-with-create-read-stream"
tags:
  - node
  - streams
created_at: "2022-10-14"

---

# Ler um arquivo em partes com createReadStream

`fs.createReadStream` permite processar os dados à medida que chegam, sem carregar o arquivo inteiro de uma vez.

```js
const fs = require("node:fs");
const stream = fs.createReadStream("notes.txt", { encoding: "utf8" });

stream.on("data", (chunk) => process.stdout.write(chunk));
stream.on("error", (error) => console.error("Erro:", error.message));
stream.on("end", () => console.log("\nLeitura concluída"));
```

Cada parte recebida não corresponde necessariamente a uma linha do arquivo.
