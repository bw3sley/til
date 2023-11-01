---
title: "Tratar elementos dinâmicos com delegação de eventos no jQuery"
author: "bw3sley"
slug: "handle-dynamic-elements-with-jquery-event-delegation"
tags:
  - jquery
  - events
created_at: "2023-11-01"

---

# Tratar elementos dinâmicos com delegação de eventos no jQuery

Com `.on(evento, seletor, função)`, o evento é registrado em um elemento pai e filtrado pelo seletor. Assim, itens criados depois também respondem.

```js
const log = [];

$("#orders").on("click", "li", function () {
  log.push($(this).data("id"));
});

// Item criado depois do registro
$("<li class='order' data-id='5'>Pedido 5</li>").appendTo("#orders").trigger("click");

$("li").first().trigger("click");

log; // [5, 1]
```

Sem delegação, `$("li").on("click", ...)` só valeria para os itens que já existiam. Com ela:

- Há um único listener no pai, em vez de um por item.
- Elementos adicionados depois funcionam sem novo registro.
- Dentro da função, `this` é o elemento que combinou com o seletor.
