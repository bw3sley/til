---
title: "Copiar elementos com clone()"
author: "bw3sley"
slug: "copy-elements-with-clone"
tags:
  - jquery
  - dom
created_at: "2023-10-04"

---

# Copiar elementos com clone()

`.clone()` cria uma cópia do elemento com todos os descendentes. Por padrão, eventos e dados **não** são copiados.

```js
const item = $("#orders li").first();
item.data("note", 1).on("click", () => console.log("clicou"));

const simple = item.clone();       // sem eventos nem dados
const full = item.clone(true);     // com eventos e dados

simple.data("note"); // undefined
full.data("note");   // 1
```

O uso típico é montar um modelo e repetir:

```js
const template = $("#row-template").clone(true).removeAttr("id");

template.find(".customer").text("Ana");
template.appendTo("#orders");
```

Atenção a `id` duplicado: uma cópia mantém o `id` do original, então remova ou troque antes de inserir. No JS puro, `cloneNode(true)` copia a estrutura, mas nunca copia os listeners.
