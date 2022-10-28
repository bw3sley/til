---
title: "Criar pastas aninhadas com fs.mkdir"
author: "bw3sley"
slug: "create-directories-with-fs-mkdir"
tags:
  - node
  - filesystem
created_at: "2022-10-27"

---

# Criar pastas aninhadas com fs.mkdir

Com `{ recursive: true }`, `fs.mkdir` cria também as pastas intermediárias que estiverem faltando. Se a pasta já existir, essa opção não gera erro por esse motivo.

```js
const fs = require("node:fs");

fs.mkdir("./notes/2022/october", { recursive: true }, (error) => {
  if (error) {
    console.error("Erro ao criar a pasta:", error.message);
    return;
  }

  console.log("Pasta disponível.");
});
```
