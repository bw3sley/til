---
title: "Alinhar a rolagem a itens com scroll-snap"
author: "bw3sley"
slug: "snap-scrolling-to-items-with-scroll-snap"
tags:
  - css
  - scroll
created_at: "2022-06-27"

---

# Alinhar a rolagem a itens com scroll-snap

`scroll-snap` faz a rolagem parar em pontos definidos, como em carrosséis, sem JavaScript.

```css
.carousel {
  display: flex;
  overflow-x: auto;
  scroll-snap-type: x mandatory;   /* eixo x, sempre encaixa */
  gap: 16px;
}

.carousel > .card {
  flex: 0 0 80%;
  scroll-snap-align: center;       /* o card para no centro */
}
```

```html
<div class="carousel">
  <article class="card">Pedido 1</article>
  <article class="card">Pedido 2</article>
  <article class="card">Pedido 3</article>
</div>
```

- `mandatory` sempre ajusta a rolagem ao ponto mais próximo. `proximity` só ajusta se estiver perto.
- `scroll-snap-align` pode ser `start`, `center` ou `end`.
- `scroll-padding` no contêiner compensa um cabeçalho fixo.

Não executado, pois depende do navegador.
