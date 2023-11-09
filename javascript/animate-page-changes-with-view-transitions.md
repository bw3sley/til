---
title: "Animar mudanças de tela com View Transitions"
author: "bw3sley"
slug: "animate-page-changes-with-view-transitions"
tags:
  - javascript
  - css
  - animation
created_at: "2023-11-09"

---

# Animar mudanças de tela com View Transitions

`document.startViewTransition()` tira uma captura do estado atual, executa a atualização do DOM e faz uma transição suave entre as duas versões. Chegou ao Chrome 111, em março de 2023.

```js
function showOrder(order) {
  const update = () => {
    document.querySelector("#detail").textContent = order.customer;
  };

  if (!document.startViewTransition) {
    update(); // navegador sem suporte: atualiza sem animação
    return;
  }

  document.startViewTransition(update);
}
```

Por padrão, a transição é um fade. Dá para personalizar com os pseudo-elementos:

```css
::view-transition-old(root),
::view-transition-new(root) {
  animation-duration: 300ms;
}

/* um elemento específico anima separadamente */
.card {
  view-transition-name: card;
}
```

Dê o mesmo `view-transition-name` ao elemento antes e depois da mudança e o navegador anima a posição e o tamanho entre eles. Não foi executado, pois depende do navegador.
