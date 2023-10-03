---
title: "Criar um plugin com $.fn.extend()"
author: "bw3sley"
slug: "create-a-plugin-with-fn-extend"
tags:
  - jquery
  - plugin
created_at: "2023-10-03"

---

# Criar um plugin com $.fn.extend()

`$.fn` é o protótipo dos objetos jQuery. Ao adicionar métodos nele, eles passam a funcionar em qualquer seleção, como os métodos nativos.

```js
$.fn.extend({
  markPaid() {
    return this.addClass("paid");
  },
});

$("li.pending").markPaid().attr("class");
// "order pending paid"
```

Boas práticas para plugins:

- Retorne `this` para manter o encadeamento.
- Use `this.each()` quando precisar tratar cada elemento separadamente.
- Combine opções com `$.extend({}, defaults, options)`.

```js
$.fn.badge = function (options) {
  const settings = $.extend({ color: "green" }, options);

  return this.each(function () {
    $(this).css("background", settings.color);
  });
};

$(".order").badge({ color: "orange" });
```
