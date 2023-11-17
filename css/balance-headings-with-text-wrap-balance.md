---
title: "Equilibrar títulos com `text-wrap: balance`"
author: "bw3sley"
slug: "balance-headings-with-text-wrap-balance"
tags:
  - css
  - typography
  - text-wrap
created_at: "2023-11-17"

---

# Equilibrar títulos com `text-wrap: balance`

Quando um título quebra em duas linhas, é comum sobrar uma palavra sozinha na segunda. `text-wrap: balance` distribui as palavras para as linhas ficarem parecidas.

## Sem e com `balance`

```css
h2 { text-wrap: wrap; }      /* padrão */
h2.equilibrado { text-wrap: balance; }
```

Para o título "Seu pedido foi enviado e chegará em até cinco dias úteis", numa coluna estreita:

```text
wrap:                                  balance:
Seu pedido foi enviado e chegará em    Seu pedido foi enviado e
até cinco dias úteis                   chegará em até cinco dias úteis
```

(Ilustração; a quebra real depende da largura e da fonte.)

## Aplicar em todos os títulos

```css
h1, h2, h3 {
  text-wrap: balance;
}
```

## Limites

- Só funciona com poucas linhas (o navegador limita o cálculo; o MDN fala em cerca de 6 linhas ou menos). Por isso é para títulos, e não para parágrafos.
- Não muda a largura do bloco, só onde cada linha quebra.
- Se o navegador não suportar, o texto simplesmente quebra do jeito normal, sem prejuízo.

## Para parágrafos

Existe `text-wrap: pretty`, que evita palavras órfãs no fim do parágrafo, mas o suporte é mais recente e menor.

Estes exemplos não foram executados, porque dependem do navegador. Confira o suporte antes de depender do efeito.
