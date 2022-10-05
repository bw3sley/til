---
title: "Ler variáveis de ambiente com process.env"
author: "bw3sley"
slug: "read-environment-variables-with-process-env"
tags:
  - node
  - environment
created_at: "2022-10-04"

---

# Ler variáveis de ambiente com process.env

No Node.js, `process.env` dá acesso às variáveis de ambiente do processo. Uma variável ausente retorna `undefined`, então é possível definir um valor padrão.

```js
const port = process.env.PORT ?? "3000";

console.log(port);
```

Os valores são strings; converta e valide o valor antes de usá-lo como número.
