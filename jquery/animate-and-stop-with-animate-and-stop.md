---
title: "Animar e interromper com animate() e stop()"
author: "bw3sley"
slug: "animate-and-stop-with-animate-and-stop"
tags:
  - jquery
  - effects
created_at: "2023-12-07"

---

# Animar e interromper com animate() e stop()

`.animate()` altera propriedades CSS numéricas ao longo do tempo. `.stop()` interrompe a animação em andamento.

```js
$("#panel").animate({ height: 200, opacity: 0.5 }, 400);
```

Sem `stop()`, repetir a ação enfileira novas animações. Passar o mouse várias vezes sobre um item faz a animação ficar rodando por muito tempo depois:

```js
$(".menu-item").hover(
  function () {
    $(this).stop(true).animate({ paddingLeft: 20 }, 200);
  },
  function () {
    $(this).stop(true).animate({ paddingLeft: 0 }, 200);
  }
);
```

O primeiro argumento de `.stop(clearQueue, jumpToEnd)` limpa a fila de animações pendentes. O segundo faz a animação saltar para o valor final.

Cores não são animadas pelo jQuery puro, só propriedades numéricas. Os efeitos dependem de timers e de layout do navegador, então o exemplo não foi executado no Node.
