---
title: "Achar o ancestral mais próximo com closest() e matches()"
author: "bw3sley"
slug: "find-the-nearest-ancestor-with-closest-and-matches"
tags:
  - javascript
  - dom
created_at: "2023-11-07"

---

# Achar o ancestral mais próximo com closest() e matches()

`closest(seletor)` sobe a partir do elemento até encontrar um que combine com o seletor. `matches(seletor)` apenas diz se o próprio elemento combina.

```html
<div class="card" id="card">
  <div class="inner">
    <button id="btn" class="primary">Ok</button>
  </div>
</div>
```

```js
const button = document.querySelector("#btn");

button.closest(".card").id;     // "card"
button.closest(".inexistente"); // null

button.matches(".primary");     // true
button.matches(".card");        // false
```

São os equivalentes nativos de `.closest()` e `.is()` do jQuery. Um uso frequente é filtrar cliques em delegação:

```js
document.addEventListener("click", (event) => {
  if (!event.target.matches("button.primary")) return;

  const card = event.target.closest(".card");
  card.classList.add("selected");
});
```
