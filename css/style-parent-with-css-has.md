---
title: "Estilizar o elemento pai com `:has()`"
author: "bw3sley"
slug: "style-parent-with-css-has"
tags:
  - css
  - seletores
created_at: "2022-10-05"

---

# Estilizar o elemento pai com `:has()`

`:has()` seleciona um elemento **com base no que existe dentro dele**. Antes, o CSS só permitia estilizar de fora para dentro; agora é possível reagir aos filhos, o que antes exigia JavaScript.

```html
<form class="signup">
  <label class="field">
    <input type="checkbox" />
    Aceito receber novidades
  </label>

  <div class="card">
    <img src="produto.jpg" alt="Produto" />
    <p>Cartão com imagem</p>
  </div>

  <div class="card">
    <p>Cartão sem imagem</p>
  </div>
</form>
```

```css
/* destaca o label quando o checkbox dentro dele está marcado */
.field:has(input:checked) {
  background: #e6f4ea;
  border: 1px solid #1e8e3e;
}

/* cartão com imagem vira duas colunas */
.card:has(img) {
  display: grid;
  grid-template-columns: 120px 1fr;
  gap: 12px;
}

/* formulário com algum campo inválido ganha borda vermelha */
.signup:has(:invalid) {
  border: 1px solid #d93025;
}
```

Tudo é decidido pelo CSS: se o checkbox for desmarcado ou a imagem for removida, o estilo do pai volta ao normal sozinho.
