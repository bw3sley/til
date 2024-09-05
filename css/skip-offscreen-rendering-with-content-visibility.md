---
title: "Pular a renderização do que está fora da tela com `content-visibility`"
author: "bw3sley"
slug: "skip-offscreen-rendering-with-content-visibility"
tags:
  - css
  - performance
  - rendering
created_at: "2024-09-05"

---

# Pular a renderização do que está fora da tela com `content-visibility`

Em uma página longa, o navegador calcula layout e pintura de tudo, mesmo do que o usuário nunca viu. Com `content-visibility: auto`, ele deixa de renderizar o que está fora da área visível até o usuário chegar perto.

## Exemplo: lista longa de pedidos

```css
.pedido {
  content-visibility: auto;
  contain-intrinsic-size: auto 120px;
}
```

- `content-visibility: auto` pula o trabalho de renderização dos elementos fora da tela.
- `contain-intrinsic-size` informa um tamanho estimado (aqui, 120px de altura). Sem ele, um elemento pulado teria altura `0`, e a barra de rolagem ficaria errada e pularia a cada seção que aparecesse.
- O `auto` no começo manda guardar o **tamanho real** depois que o elemento já foi renderizado uma vez.

## Quando vale a pena

Em páginas com muitas seções independentes: listagem de pedidos, feed, comentários, rodapés grandes. Para dezenas de itens, o ganho é pequeno.

## Cuidados

- O conteúdo pulado continua acessível para a busca da página (`Ctrl+F`) e para leitores de tela.
- Em um item pulado, o layout dele não existe. Medir o tamanho por JavaScript logo no carregamento pode dar um valor diferente do final.
- Um valor de `contain-intrinsic-size` muito diferente do real faz a página "pular" ao rolar.
- Aplique em blocos grandes e independentes, não em cada `<li>` pequeno.

## Suporte

Segundo o `@mdn/browser-compat-data`: `content-visibility` no Chrome 85, Firefox 125 e Safari 18. `contain-intrinsic-size` no Chrome 83, Firefox 107 e Safari 17.

Não executado: depende de um navegador e de uma medição de desempenho na sua página. Meça antes e depois.
