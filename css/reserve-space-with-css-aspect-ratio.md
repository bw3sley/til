---
title: "Reservar espaço com `aspect-ratio`"
author: "bw3sley"
slug: "reserve-space-with-css-aspect-ratio"
tags:
  - css
  - layout
created_at: "2022-10-07"

---

# Reservar espaço com `aspect-ratio`

`aspect-ratio` define a proporção entre largura e altura de um elemento. O navegador calcula a altura a partir da largura, então a área fica reservada antes de a imagem ou o vídeo carregar, evitando que o conteúdo "pule".

```html
<article class="card">
  <div class="thumb">
    <img src="capa.jpg" alt="Capa do curso" />
  </div>
  <h2>Curso de CSS</h2>
</article>

<iframe
  class="video"
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="Aula em vídeo"
></iframe>
```

```css
.card {
  width: 320px;
}

.thumb {
  aspect-ratio: 16 / 9; /* altura = largura x 9 / 16 */
  background: #e5e7eb; /* mostra a área enquanto a imagem carrega */
}

.thumb img {
  width: 100%;
  height: 100%;
  object-fit: cover; /* preenche sem distorcer */
}

.video {
  width: 100%;
  aspect-ratio: 16 / 9;
  border: 0;
}
```

Com a largura de 320px, a área da miniatura já nasce com 180px de altura. Antes do `aspect-ratio`, o truque era usar `padding-top: 56.25%`.
