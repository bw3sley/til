---
title: "Verificar dados associados a um elemento com $.hasData()"
author: "bw3sley"
slug: "check-stored-data-with-hasdata"
tags:
  - jquery
  - data
created_at: "2023-09-04"

---

# Verificar dados associados a um elemento com $.hasData()

`$.hasData(elemento)` informa se o elemento DOM tem algum dado guardado com `.data()`, sem criar nada para isso.

```js
const card = $("#card");

$.hasData(card[0]);          // false

card.data("customer", "Ana");
$.hasData(card[0]);          // true

card.removeData();
$.hasData(card[0]);          // false
```

Ele recebe o elemento DOM puro, e não o objeto jQuery, por isso o `[0]`. Como `.data()` cria a estrutura interna ao ser chamado, usar `$.hasData` é a forma de checar sem efeito colateral.
