---
title: "Animar de e para `auto` com `interpolate-size`"
author: "bw3sley"
slug: "animate-to-auto-height-with-interpolate-size"
tags:
  - css
  - animation
  - transitions
created_at: "2024-09-24"

---

# Animar de e para `auto` com `interpolate-size`

Uma transição de `height: 0` para `height: auto` nunca funcionou: o navegador não consegue interpolar entre um número e a palavra `auto`. A propriedade `interpolate-size` liga essa possibilidade.

## Exemplo: um painel que abre e fecha

```css
:root {
  interpolate-size: allow-keywords;
}

.detalhes {
  height: 0;
  overflow: hidden;
  transition: height 0.3s;
}

.detalhes.aberto {
  height: auto;
}
```

Com `interpolate-size: allow-keywords`, a altura anima até o tamanho real do conteúdo. Sem ela, o painel **pula** para a altura final. Declarar no `:root` vale para a página toda. Também dá para ligar só em um elemento.

Também funciona com `width`, `min-height`, `max-width` e com outras palavras como `min-content` e `fit-content`.

## O que fazia antes

- `max-height` com um valor grande, que cria um atraso na animação e exige um valor chutado.
- JavaScript que mede a altura e a escreve em `px`.
- `grid-template-rows: 0fr` para `1fr`.

## Cuidados

- O suporte ainda é restrito. Segundo o `@mdn/browser-compat-data`: Chrome 129, Firefox sem suporte e Safari em versão de pré-visualização. Em quem não suporta, o painel só abre sem animação, o que é um plano B aceitável.
- Use `@media (prefers-reduced-motion: no-preference)` ao redor da transição.
- Verifique o suporte atual antes de depender dela.

Não executado: depende de um navegador. Os trechos seguem a documentação do MDN.
