---
title: "Cortar textos longos em N linhas com line-clamp"
author: "bw3sley"
slug: "clamp-long-text-with-line-clamp"
tags:
  - css
  - text
created_at: "2022-07-05"

---

# Cortar textos longos em N linhas com line-clamp

`line-clamp` limita o texto a um número de linhas e coloca reticências no final.

```css
.order-description {
  display: -webkit-box;
  -webkit-box-orient: vertical;
  -webkit-line-clamp: 3;       /* no máximo 3 linhas */
  line-clamp: 3;
  overflow: hidden;
}
```

```html
<p class="order-description">
  Pedido com uma descrição muito longa que será cortada depois da terceira linha...
</p>
```

As propriedades com prefixo `-webkit-` ainda são necessárias, e o suporte funciona em todos os navegadores principais. A propriedade sem prefixo, `line-clamp`, vem junto para os navegadores que a adotarem.

Para uma linha só, `text-overflow: ellipsis` com `white-space: nowrap` continua sendo o caminho. Não executado, pois depende do navegador.
