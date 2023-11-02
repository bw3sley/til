---
title: "Tratar elementos dinâmicos com delegação de eventos"
author: "bw3sley"
slug: "handle-dynamic-elements-with-event-delegation"
tags:
  - javascript
  - events
created_at: "2023-11-01"

---

# Tratar elementos dinâmicos com delegação de eventos

A delegação de eventos coloca um único listener no elemento pai e usa `event.target` para descobrir qual filho originou o clique. Funciona também para itens criados depois.

```js
const list = document.querySelector("#orders");

list.addEventListener("click", (event) => {
  const item = event.target.closest("li");

  if (!item || !list.contains(item)) return;

  console.log(`Pedido ${item.dataset.id}`);
});

const novo = document.createElement("li");
novo.dataset.id = "5";
novo.textContent = "Pedido 5";
list.append(novo); // já responde ao clique, sem novo listener
```

O `closest("li")` evita um problema comum: se o clique for em um `span` dentro do `li`, `event.target` seria o `span`. Subir até o `li` garante o elemento certo.

Os eventos precisam borbulhar até o pai. `focus` e `blur` não borbulham, então use `focusin` e `focusout`.
