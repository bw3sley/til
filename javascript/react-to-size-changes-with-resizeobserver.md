---
title: "Reagir a mudanças de tamanho com ResizeObserver"
author: "bw3sley"
slug: "react-to-size-changes-with-resizeobserver"
tags:
  - javascript
  - dom
created_at: "2022-05-06"

---

# Reagir a mudanças de tamanho com ResizeObserver

`ResizeObserver` avisa quando o tamanho de um elemento muda, seja pela janela, seja por conteúdo. Diferente do evento `resize`, que só vale para a janela, ele observa qualquer elemento.

```js
const panel = document.querySelector("#panel");

const observer = new ResizeObserver((entries) => {
  for (const entry of entries) {
    const { width } = entry.contentRect;

    entry.target.classList.toggle("compact", width < 400);
  }
});

observer.observe(panel);
```

Com isso, o componente muda de layout pelo **próprio** tamanho, e não pelo da janela, um comportamento parecido com o das container queries do CSS, mas controlado por JavaScript.

Para evitar o erro de loop (`ResizeObserver loop completed with undelivered notifications`), não altere o tamanho do elemento observado dentro do callback. Depende do navegador, então o exemplo não foi executado.
