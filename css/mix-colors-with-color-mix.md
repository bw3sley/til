---
title: "Misturar cores com color-mix()"
author: "bw3sley"
slug: "mix-colors-with-color-mix"
tags:
  - css
  - color
created_at: "2023-10-24"

---

# Misturar cores com color-mix()

`color-mix()` mistura duas cores em um espaço de cor escolhido, direto no CSS. Chegou ao Chrome 111, em março de 2023.

```css
:root {
  --brand: #2563eb;
}

.button {
  background: var(--brand);
}

.button:hover {
  /* 80% da cor da marca + 20% de preto */
  background: color-mix(in srgb, var(--brand) 80%, black);
}

.badge {
  /* a mesma cor com 15% de opacidade, para fundos suaves */
  background: color-mix(in srgb, var(--brand) 15%, transparent);
}
```

A sintaxe é `color-mix(in <espaço>, <cor> [porcentagem], <cor> [porcentagem])`. Sem porcentagens, a mistura é 50% para cada cor.

Assim, variações de uma cor de marca (hover, borda e fundo suave) vêm de uma única variável, sem repetir códigos hexadecimais. Não foi executado, pois depende do navegador.
