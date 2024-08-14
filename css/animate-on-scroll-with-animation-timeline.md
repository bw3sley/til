---
title: "Animar com a rolagem usando `animation-timeline`"
author: "bw3sley"
slug: "animate-on-scroll-with-animation-timeline"
tags:
  - css
  - animation
  - scroll
created_at: "2024-08-13"

---

# Animar com a rolagem usando `animation-timeline`

Com `animation-timeline`, o progresso de uma animação CSS deixa de depender do tempo e passa a depender da **rolagem**. Não precisa de `IntersectionObserver` nem de `scroll` listener em JavaScript.

## Barra de progresso de leitura

```css
.barra {
  position: fixed;
  top: 0;
  left: 0;
  height: 4px;
  width: 100%;
  background: rebeccapurple;
  transform-origin: left;
  animation: crescer linear;
  animation-timeline: scroll();   /* acompanha a rolagem da página */
}

@keyframes crescer {
  from { transform: scaleX(0); }
  to   { transform: scaleX(1); }
}
```

No topo da página a barra está vazia, e no final está cheia.

## Aparecer ao entrar na tela

`view()` acompanha a posição do próprio elemento dentro da área visível:

```css
.cartao-de-pedido {
  animation: aparecer linear both;
  animation-timeline: view();
  animation-range: entry 0% cover 30%;
}

@keyframes aparecer {
  from { opacity: 0; transform: translateY(24px); }
  to   { opacity: 1; transform: none; }
}
```

- `animation-range` escolhe em que trecho da rolagem a animação acontece (`entry`, `exit`, `cover`, `contain`).
- Declare `animation-timeline` **depois** do shorthand `animation`, pois o shorthand a reinicia.

## Cuidados

- Sem suporte, a animação não roda e o elemento fica no estado normal. Teste com `@supports (animation-timeline: view())`.
- Respeite `prefers-reduced-motion` em animações de entrada.
- Com `animation-timeline`, a duração em segundos deixa de definir o ritmo: quem define é a rolagem.

## Suporte

Segundo o `@mdn/browser-compat-data`: Chrome 115, Firefox 159 e Safari 26.

Não executado: depende de um navegador. Os trechos seguem os exemplos da documentação do MDN.
