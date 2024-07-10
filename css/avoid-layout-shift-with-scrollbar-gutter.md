---
title: "Evitar que o layout pule com `scrollbar-gutter`"
author: "bw3sley"
slug: "avoid-layout-shift-with-scrollbar-gutter"
tags:
  - css
  - layout
  - scroll
created_at: "2024-07-09"

---

# Evitar que o layout pule com `scrollbar-gutter`

Quando o conteúdo cresce e aparece a barra de rolagem, a largura disponível diminui e todo o layout "pula" alguns pixels para o lado. O `scrollbar-gutter` reserva o espaço da barra antes dela existir.

## O problema

Um modal ou uma lista que filtra pedidos:

```css
.lista {
  height: 300px;
  overflow: auto;
}
```

Com 3 pedidos, não há barra. Ao filtrar e aparecerem 30 pedidos, a barra surge, ocupa cerca de 15 px e o conteúdo se estreita. Textos podem quebrar em outras linhas, e o layout se mexe.

Isso acontece em sistemas com barras "clássicas" (que ocupam espaço), como o Windows. Em macOS e celulares, as barras flutuam e não ocupam espaço.

## A correção

```css
.lista {
  height: 300px;
  overflow: auto;
  scrollbar-gutter: stable;
}
```

Com `stable`, o espaço da barra fica reservado **sempre**, mesmo quando ela não aparece.

## Os valores

- `auto`: o padrão. O espaço só existe quando há barra.
- `stable`: reserva o espaço na borda onde a barra apareceria.
- `stable both-edges`: reserva nos **dois** lados, mantendo o conteúdo centralizado.

```css
.modal {
  overflow: auto;
  scrollbar-gutter: stable both-edges;
}
```

## Na página inteira

```css
html {
  scrollbar-gutter: stable;
}
```

Evita o pulo ao navegar entre uma página curta e uma longa, uma queixa comum em sistemas com várias telas.

## Cuidados

- Só afeta elementos com rolagem (`overflow: auto` ou `scroll`) e só quando a barra ocupa espaço.
- `overflow: hidden` não reserva espaço, mas, no `html`, o efeito pode aparecer quando a rolagem é bloqueada por um modal. O `stable` resolve esse caso também.
- Compatibilidade: Chrome 94, Firefox 97 e Safari 18.2.

Os exemplos de CSS não foram executados em navegador. A compatibilidade vem do `browser-compat-data`.
