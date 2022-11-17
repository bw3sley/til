---
title: "Carregar imagens sob demanda com `loading="lazy"`"
author: "bw3sley"
slug: "lazy-load-images-with-loading-attribute"
tags:
  - html
  - imagem
  - performance
created_at: "2022-11-17"

---

# Carregar imagens sob demanda com `loading="lazy"`

O atributo `loading="lazy"` faz o navegador baixar a imagem **só quando ela está perto de aparecer na tela**. Isso reduz o consumo de dados e acelera o carregamento inicial, sem nenhum JavaScript.

```html
<!-- imagem do topo: carregar logo (padrão é eager) -->
<img src="hero.jpg" alt="Banner principal" width="1200" height="600" />

<!-- imagens mais abaixo: carregar quando o usuário se aproximar -->
<img
  src="produto-1.jpg"
  alt="Tênis de corrida"
  width="400"
  height="300"
  loading="lazy"
/>

<img
  src="produto-2.jpg"
  alt="Mochila de viagem"
  width="400"
  height="300"
  loading="lazy"
/>

<iframe
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="Vídeo de apresentação"
  loading="lazy"
></iframe>
```

- **`lazy`:** adia o carregamento até a imagem ficar próxima da área visível.
- **`eager`:** carrega na hora (comportamento padrão).
- **`width` e `height`:** reservam o espaço da imagem e evitam que o layout se mexa quando ela chega.

Não use `lazy` nas imagens que aparecem logo no topo da página: elas devem carregar o quanto antes.
