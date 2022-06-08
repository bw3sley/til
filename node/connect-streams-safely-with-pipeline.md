---
title: "Encadear streams com stream/promises pipeline"
author: "bw3sley"
slug: "connect-streams-safely-with-pipeline"
tags:
  - node
  - streams
created_at: "2022-06-08"

---

# Encadear streams com stream/promises pipeline

`pipeline` liga várias streams em sequência, repassa erros de qualquer etapa e fecha todas ao final. Na versão de `node:stream/promises`, retorna uma promise.

```js
import { pipeline } from "node:stream/promises";
import { Readable, Transform } from "node:stream";

const upper = new Transform({
  transform(chunk, encoding, callback) {
    callback(null, chunk.toString().toUpperCase());
  },
});

let output = "";

await pipeline(
  Readable.from(["ana ", "bruno"]),
  upper,
  async function (source) {
    for await (const chunk of source) output += chunk;
  }
);

output; // "ANA BRUNO"
```

Com arquivos, o padrão é o mesmo:

```js
import { createReadStream, createWriteStream } from "node:fs";
import { createGzip } from "node:zlib";

await pipeline(
  createReadStream("orders.csv"),
  createGzip(),
  createWriteStream("orders.csv.gz")
);
```

Com `.pipe()` solto, um erro no meio pode deixar as outras streams abertas. O `pipeline` resolve isso.
