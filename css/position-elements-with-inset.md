---
title: "Posicionar elementos com `inset`"
author: "bw3sley"
slug: "position-elements-with-inset"
tags:
  - css
  - position
  - layout
created_at: "2023-12-15"

---

# Posicionar elementos com `inset`

`inset` é um atalho para `top`, `right`, `bottom` e `left` ao mesmo tempo.

## Antes

```css
.sobreposicao {
  position: absolute;
  top: 0;
  right: 0;
  bottom: 0;
  left: 0;
}
```

## Com `inset`

```css
.sobreposicao {
  position: absolute;
  inset: 0;
}
```

O elemento cobre todo o pai posicionado. É um padrão comum para camadas de carregamento sobre um card de pedido.

## Valores como no `margin`

```css
inset: 10px;            /* os 4 lados */
inset: 0 16px;          /* topo/base 0, laterais 16px */
inset: 0 0 auto 0;      /* topo, direita, base, esquerda */
```

A ordem é a mesma do `margin`: topo, direita, base, esquerda.

## Camada de carregamento sobre um card

```html
<article class="card">
  <p>Pedido #1042</p>
  <div class="carregando">Atualizando…</div>
</article>
```

```css
.card {
  position: relative;
}

.carregando {
  position: absolute;
  inset: 0;
  display: grid;
  place-items: center;
  background: rgb(255 255 255 / 0.8);
}
```

## Variantes lógicas

```css
.faixa {
  position: absolute;
  inset-inline: 0;   /* esquerda e direita (segue a direção do texto) */
  inset-block-end: 0; /* embaixo */
}
```

`inset-inline` e `inset-block` seguem a direção da escrita. Isso evita refazer o CSS para idiomas que leem da direita para a esquerda.

## Lembrete

`inset` só tem efeito em elementos com `position` diferente de `static`. Num elemento estático, ele é ignorado.

Estes exemplos não foram executados, porque dependem do layout do navegador.
