---
title: "Reagir a mudanças no DOM com MutationObserver"
author: "bw3sley"
slug: "react-to-dom-changes-with-mutationobserver"
tags:
  - javascript
  - dom
created_at: "2022-04-28"

---

# Reagir a mudanças no DOM com MutationObserver

`MutationObserver` avisa quando filhos, atributos ou textos de um elemento mudam. É útil quando outro script altera a página e você precisa reagir.

```js
const list = document.querySelector("#orders");

const observer = new MutationObserver((mutations) => {
  for (const mutation of mutations) {
    if (mutation.type === "childList") {
      console.log("Adicionados:", mutation.addedNodes.length);
      console.log("Removidos:", mutation.removedNodes.length);
    }
  }
});

observer.observe(list, { childList: true });

list.append(document.createElement("li"));
// Adicionados: 1
// Removidos: 0
```

As opções definem o que observar:

- `childList`: filhos adicionados ou removidos.
- `attributes`: atributos alterados (com `attributeFilter` para limitar).
- `subtree`: observa também os descendentes.
- `characterData`: mudanças em textos.

As notificações chegam em lote, de forma assíncrona, após as mudanças. Chame `observer.disconnect()` quando não precisar mais. Depende do DOM do navegador, então o exemplo não foi executado.
