---
title: "Escrever regras aninhadas com CSS Nesting"
author: "bw3sley"
slug: "write-nested-rules-with-css-nesting"
tags:
  - css
  - nesting
  - selectors
created_at: "2023-04-04"

---

# Escrever regras aninhadas com CSS Nesting

O CSS agora aceita regras dentro de regras, sem precisar de Sass para isso. O `&` representa o seletor pai.

## Antes

```css
.card { padding: 16px; }
.card .titulo { font-weight: 700; }
.card .titulo:hover { text-decoration: underline; }
.card.destaque { border: 2px solid gold; }
```

## Com nesting

```css
.card {
  padding: 16px;

  & .titulo {
    font-weight: 700;

    &:hover {
      text-decoration: underline;
    }
  }

  &.destaque {
    border: 2px solid gold;
  }
}
```

## O que o `&` muda

```css
.pedido {
  & .valor { }      /* .pedido .valor: descendente (com espaço) */
  &:hover { }       /* .pedido:hover: o próprio elemento */
  &.pago { }        /* .pedido.pago: o próprio, com a classe */
  .lista & { }      /* .lista .pedido: o pai vem depois */
}
```

O último caso, com o `&` no final, serve para mudar o elemento conforme o contexto onde ele está.

## Media queries dentro da regra

```css
.menu {
  display: none;

  @media (min-width: 768px) {
    display: flex;
  }
}
```

A media query fica junto do componente, e não numa seção separada do arquivo.

## Cuidados

- O aninhamento aumenta a especificidade do mesmo jeito que o seletor escrito por extenso. `.card { & .titulo { } }` vale o mesmo que `.card .titulo`.
- Aninhar demais deixa o CSS difícil de ler. Dois ou três níveis costumam bastar.
- Confira o suporte dos navegadores antes de usar em produção.

Estes exemplos não foram executados, porque dependem do navegador.
