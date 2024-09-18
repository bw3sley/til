---
title: "Ajustar cores com a sintaxe de cor relativa"
author: "bw3sley"
slug: "adjust-colors-with-relative-color-syntax"
tags:
  - css
  - colors
  - design-tokens
created_at: "2024-09-17"

---

# Ajustar cores com a sintaxe de cor relativa

A cor relativa deriva uma cor nova a partir de outra: `rgb(from <cor> r g b / alpha)`. A cor de origem é decomposta em canais (`r`, `g`, `b` e `alpha`), que podem ser reaproveitados ou recalculados. Assim, uma única variável gera suas variantes, sem declarar uma cor para cada uso.

## Exemplo: uma cor, várias variantes

```css
:root {
  --marca: rebeccapurple;
}

.botao {
  background: var(--marca);
}

.botao:hover {
  /* mais clara */
  background: hsl(from var(--marca) h s calc(l + 10));
}

.botao-fantasma {
  /* a mesma cor com 20% de opacidade */
  background: rgb(from var(--marca) r g b / 20%);
}
```

Se a cor da marca mudar, as variantes mudam junto.

## Como ler a sintaxe

```css
rgb(from red r g b)          /* igual à origem */
rgb(from red 255 g b)        /* troca só o vermelho */
rgb(from red r g b / 50%)    /* mesma cor, metade da opacidade */
hsl(from red h s calc(l / 2)) /* metade da luminosidade */
```

Se você não informar a opacidade, ela vem da cor de origem (não é `100%`).

O `from` aceita qualquer cor válida: um nome, uma variável (`var(--marca)`), `currentColor` ou outra cor relativa. Qualquer função de cor, como `hsl()`, `oklch()` ou `lab()`, também aceita.

## Cuidados

- O valor calculado sai em `color(srgb ...)` ao ser lido pelo JavaScript, pois a conversão vai para um espaço mais amplo.
- Para clarear ou escurecer, `oklch()` costuma dar resultado mais uniforme que `hsl()`.
- Use `@supports (color: rgb(from red r g b))` para ter um plano B.
- `color-mix()` é a outra opção, quando você quer misturar duas cores em vez de alterar uma.

## Suporte

Segundo o `@mdn/browser-compat-data`, para `rgb()` com sintaxe relativa: Chrome 122, Firefox 128 e Safari 18.

Não executado: depende de um navegador. Os trechos seguem a documentação do MDN.
