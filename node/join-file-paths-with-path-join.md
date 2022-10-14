---
title: "Montar caminhos de arquivos com path.join"
author: "bw3sley"
slug: "join-file-paths-with-path-join"
tags:
  - node
  - filesystem
created_at: "2022-10-13"

---

# Montar caminhos de arquivos com path.join

`path.join` combina segmentos e normaliza o resultado usando o separador da plataforma.

```js
const path = require("node:path");
const filename = path.join("reports", "2022", "summary.txt");

console.log(filename);
// Linux/macOS: reports/2022/summary.txt
// Windows: reports\2022\summary.txt
```

O caminho é relativo ao diretório de trabalho quando usado para acessar um arquivo; `join` não verifica se ele existe.
