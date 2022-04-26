---
title: "Carregar mais itens ao rolar com IntersectionObserver"
author: "bw3sley"
slug: "load-more-items-on-scroll-with-intersectionobserver"
tags:
  - javascript
  - dom
  - performance
created_at: "2022-04-25"

---

# Carregar mais itens ao rolar com IntersectionObserver

`IntersectionObserver` avisa quando um elemento entra ou sai da área visível, sem escutar `scroll` e sem calcular posições à mão.

```js
const sentinel = document.querySelector("#sentinel"); // elemento vazio no fim da lista
let page = 1;

const observer = new IntersectionObserver(
  (entries) => {
    const [entry] = entries;
    if (!entry.isIntersecting) return;

    page += 1;
    loadOrders(page); // busca e adiciona mais pedidos à lista
  },
  { rootMargin: "200px" } // dispara 200 px antes de chegar ao fim
);

observer.observe(sentinel);
```

- `isIntersecting` é `true` quando o elemento está visível.
- `threshold` define quanto do elemento precisa aparecer (de 0 a 1).
- `observer.unobserve(el)` ou `observer.disconnect()` param a observação.

O mesmo recurso serve para carregar imagens sob demanda e para marcar o item de menu da seção atual. Depende do DOM do navegador, então o exemplo não foi executado.
