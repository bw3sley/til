---
title: "Converter e validar a porta de ambiente com Zod"
author: "bw3sley"
slug: "coerce-environment-port-with-zod"
tags:
  - node
  - zod
  - environment
created_at: "2023-06-08"

---

# Converter e validar a porta de ambiente com Zod

No Zod 3.20 ou posterior, `z.coerce.number()` converte a entrada para número antes da validação. O valor padrão é aplicado quando a entrada é `undefined`.

```js
const { z } = require("zod");
const portSchema = z.coerce.number().int().min(1).max(65535).default(3333);
const port = portSchema.parse(process.env.PORT);
```

Uma string vazia é convertida para zero e rejeitada pelo limite mínimo; entradas inválidas fazem `parse` lançar um erro.
