---
title: "Ler formulários com serialize() e serializeArray()"
author: "bw3sley"
slug: "serialize-forms-with-serialize-and-serializearray"
tags:
  - jquery
  - forms
created_at: "2023-12-12"

---

# Ler formulários com serialize() e serializeArray()

`.serialize()` transforma os campos de um formulário em uma string de query. `.serializeArray()` devolve um array de objetos com `name` e `value`.

```html
<form id="order-form">
  <input name="customer" value="Ana">
  <input name="total" value="50">
</form>
```

```js
$("#order-form").serialize();
// "customer=Ana&total=50"

$("#order-form").serializeArray();
// [{ name: "customer", value: "Ana" }, { name: "total", value: "50" }]
```

Para virar um objeto simples:

```js
const data = Object.fromEntries(
  $("#order-form").serializeArray().map(({ name, value }) => [name, value])
);
// { customer: "Ana", total: "50" }
```

Só entram campos com `name`, e campos desabilitados, `checkbox` e `radio` não marcados ficam de fora.
