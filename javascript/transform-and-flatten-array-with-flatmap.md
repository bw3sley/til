---
title: "Transformar e achatar um array com flatMap"
author: "bw3sley"
slug: "transform-and-flatten-array-with-flatmap"
tags:
  - javascript
  - arrays
created_at: "2022-10-03"

---

# Transformar e achatar um array com flatMap

`flatMap` aplica uma função a cada elemento e achata em um nível os arrays retornados.

```js
const words = ["bom dia", "até logo"];
const parts = words.flatMap((word) => word.split(" "));

// parts: ["bom", "dia", "até", "logo"]
```
