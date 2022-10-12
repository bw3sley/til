---
title: "Criar fonte fluida com `clamp()`"
author: "bw3sley"
slug: "use-clamp-for-fluid-font-size"
tags:
  - css
  - tipografia
  - responsivo
created_at: "2022-10-12"

---

# Criar fonte fluida com `clamp()`

`clamp(mínimo, ideal, máximo)` escolhe um valor que cresce com a tela, mas nunca passa dos limites. Serve para tamanhos de fonte e espaçamentos que se adaptam sem media queries.

```css
:root {
  /* nunca menor que 1rem, nunca maior que 2.5rem */
  --title-size: clamp(1rem, 2.5vw + 0.5rem, 2.5rem);
}

h1 {
  font-size: var(--title-size);
}

.container {
  /* largura de 90% da tela, limitada entre 320px e 960px */
  width: clamp(320px, 90%, 960px);
  margin-inline: auto;

  /* espaço lateral que cresce junto com a tela */
  padding-inline: clamp(1rem, 4vw, 3rem);
}
```

```html
<div class="container">
  <h1>Título que acompanha o tamanho da tela</h1>
  <p>O conteúdo fica centralizado e com largura controlada.</p>
</div>
```

- Em telas pequenas, o valor do meio é menor que o mínimo, então vale `1rem`.
- No meio do caminho, o valor ideal (`2.5vw + 0.5rem`) é usado.
- Em telas grandes, o valor ideal passa do máximo, então vale `2.5rem`.

Misturar `rem` com `vw` no valor ideal mantém o respeito ao zoom de texto do navegador.
