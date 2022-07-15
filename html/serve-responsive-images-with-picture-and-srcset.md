---
title: "Servir imagens responsivas com picture e srcset"
author: "bw3sley"
slug: "serve-responsive-images-with-picture-and-srcset"
tags:
  - html
  - images
created_at: "2022-07-15"

---

# Servir imagens responsivas com picture e srcset

`srcset` com `sizes` deixa o navegador escolher o arquivo mais adequado à largura da tela e à densidade de pixels. `<picture>` permite trocar formato ou recorte.

```html
<img
  src="order-800.jpg"
  srcset="order-400.jpg 400w, order-800.jpg 800w, order-1600.jpg 1600w"
  sizes="(max-width: 600px) 100vw, 600px"
  alt="Foto do pedido"
  width="600"
  height="400"
>
```

`400w` informa a largura real de cada arquivo, e `sizes` informa o espaço que a imagem ocupa na página.

Para oferecer um formato moderno com fallback:

```html
<picture>
  <source type="image/avif" srcset="order.avif">
  <source type="image/webp" srcset="order.webp">
  <img src="order.jpg" alt="Foto do pedido" width="600" height="400">
</picture>
```

O navegador usa o primeiro `<source>` que entende e cai no `<img>` se nenhum servir. O `alt`, `width` e `height` ficam sempre no `<img>`. Não executado, pois depende do navegador.
