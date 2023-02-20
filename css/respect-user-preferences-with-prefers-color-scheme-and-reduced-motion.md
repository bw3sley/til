---
title: "Respeitar preferências do usuário com `prefers-color-scheme` e `prefers-reduced-motion`"
author: "bw3sley"
slug: "respect-user-preferences-with-prefers-color-scheme-and-reduced-motion"
tags:
  - css
  - accessibility
  - media-queries

created_at: "2023-02-20"

---

# Respeitar preferências do usuário com `prefers-color-scheme` e `prefers-reduced-motion`

O sistema do usuário já informa se ele prefere tema escuro ou menos animação. O CSS consegue ler isso.

## Tema escuro

```css
:root {
  --bg: #ffffff;
  --text: #1f2937;
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #111827;
    --text: #f3f4f6;
  }
}

body {
  background: var(--bg);
  color: var(--text);
}
```

Os componentes usam só `var(--bg)` e `var(--text)`; a troca fica num lugar só.

## Animação reduzida

```css
.toast {
  transition: transform 300ms ease;
}

@media (prefers-reduced-motion: reduce) {
  .toast {
    transition: none;
  }
}
```

Pessoas com sensibilidade a movimento ativam essa opção no sistema. Respeitá-la é acessibilidade, não detalhe.

## Ler no JavaScript

```js
window.matchMedia("(prefers-color-scheme: dark)").matches;
```

Esses exemplos não foram executados, porque dependem do navegador e da configuração do sistema.
