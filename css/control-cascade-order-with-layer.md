---
title: "Controlar a ordem da cascata com `@layer`"
author: "bw3sley"
slug: "control-cascade-order-with-layer"
tags:
  - css
  - cascata
created_at: "2022-06-13"

---

# Controlar a ordem da cascata com `@layer`

`@layer` agrupa regras em camadas com **ordem definida por você**. Uma camada posterior vence a anterior mesmo que o seletor da anterior seja mais específico, o que evita guerras de especificidade e de `!important`.

```css
/* a ordem de declaração define quem vence: utilities > components > base */
@layer base, components, utilities;

@layer base {
  a {
    color: blue;
  }
}

@layer components {
  /* seletor mais específico, mas em uma camada anterior a utilities */
  nav ul li a.link {
    color: green;
  }
}

@layer utilities {
  .text-red {
    color: red; /* seletor simples, mas a camada vence */
  }
}
```

```html
<nav>
  <ul>
    <li><a class="link text-red" href="/">Início</a></li>
  </ul>
</nav>
```

O link fica **vermelho**: `utilities` vem depois de `components` na lista, então ganha mesmo com um seletor menos específico.

Estilos fora de qualquer `@layer` vencem os que estão em camadas, então o CSS sem camada sempre tem a última palavra.
