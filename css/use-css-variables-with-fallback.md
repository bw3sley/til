---
title: "Usar variáveis CSS com valor de fallback"
author: "bw3sley"
slug: "use-css-variables-with-fallback"
tags:
  - css
  - variaveis
created_at: "2022-11-09"

---

# Usar variáveis CSS com valor de fallback

Uma variável CSS (*custom property*) se declara com `--nome` e se lê com `var(--nome)`. O segundo argumento de `var()` é um **valor de fallback**, usado quando a variável não existe.

```css
:root {
  --color-primary: #2563eb;
  --radius: 8px;
}

.button {
  background: var(--color-primary);
  border-radius: var(--radius);

  /* --button-padding não existe: usa o fallback 12px 20px */
  padding: var(--button-padding, 12px 20px);

  /* o fallback pode ser outra variável */
  color: var(--button-text, var(--color-on-primary, white));
}

/* a variável pode ser redefinida em um escopo menor */
.button.compact {
  --button-padding: 6px 10px;
}

.card.dark {
  --color-primary: #60a5fa;
}
```

```html
<button class="button">Padrão</button>
<button class="button compact">Compacto</button>
```

- O primeiro botão usa o fallback `12px 20px`.
- O segundo define `--button-padding` e usa `6px 10px`.
- Variáveis herdam: redefinir no pai muda o valor em todos os filhos, algo que variáveis de pré-processadores (Sass) não fazem em tempo de execução.

O fallback só vale quando a variável **não está definida**; um valor inválido definido por você não aciona o fallback.
