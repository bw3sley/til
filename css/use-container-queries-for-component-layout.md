---
title: "Adaptar um componente ao tamanho do container com `@container`"
author: "bw3sley"
slug: "use-container-queries-for-component-layout"
tags:
  - css
  - responsivo
created_at: "2022-10-06"

---

# Adaptar um componente ao tamanho do container com `@container`

Uma media query olha para a **largura da tela**. Uma container query olha para a **largura do elemento pai**, então o mesmo componente se adapta sozinho, esteja numa coluna estreita ou numa área larga.

```html
<main class="layout">
  <aside class="sidebar">
    <div class="card-wrapper">
      <article class="card">
        <img src="produto.jpg" alt="Produto" />
        <h2>Tênis de corrida</h2>
        <p>R$ 299,00</p>
      </article>
    </div>
  </aside>

  <section class="content">
    <div class="card-wrapper">
      <article class="card">
        <img src="produto.jpg" alt="Produto" />
        <h2>Tênis de corrida</h2>
        <p>R$ 299,00</p>
      </article>
    </div>
  </section>
</main>
```

```css
.card-wrapper {
  container-type: inline-size; /* observa a largura deste elemento */
  container-name: card;
}

.card {
  display: block; /* container estreito: layout em coluna */
}

@container card (min-width: 500px) {
  .card {
    display: flex; /* container largo: imagem ao lado do texto */
    gap: 16px;
  }
}
```

O mesmo `.card` aparece em coluna na barra lateral e em linha na área de conteúdo, sem nenhuma media query.
