---
title: "Alinhar grids aninhados com subgrid"
author: "bw3sley"
slug: "align-nested-grids-with-subgrid"
tags:
  - css
  - grid
created_at: "2023-09-13"

---

# Alinhar grids aninhados com subgrid

`subgrid` faz um grid filho usar as linhas ou colunas do grid pai, em vez de criar as suas. Os itens internos de cards diferentes ficam alinhados entre si. Chegou aos navegadores principais em setembro de 2023, com o Chrome 117.

```css
.orders {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 16px;
}

.order-card {
  display: grid;
  grid-row: span 3;                 /* ocupa 3 linhas do pai */
  grid-template-rows: subgrid;      /* usa essas linhas */
}
```

```html
<div class="orders">
  <article class="order-card"><h3>Ana</h3><p>Pedido curto</p><button>Pagar</button></article>
  <article class="order-card"><h3>Bruno</h3><p>Pedido com uma descrição bem mais longa</p><button>Pagar</button></article>
</div>
```

Sem `subgrid`, cada card teria linhas próprias, e os botões ficariam em alturas diferentes quando o texto de um card fosse maior. Com ele, título, descrição e botão de todos os cards ficam alinhados.

Não foi executado, pois depende da renderização do navegador.
