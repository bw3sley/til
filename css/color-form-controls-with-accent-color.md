---
title: "Colorir checkbox e radio com accent-color"
author: "bw3sley"
slug: "color-form-controls-with-accent-color"
tags:
  - css
  - forms
created_at: "2022-07-13"

---

# Colorir checkbox e radio com accent-color

`accent-color` muda a cor de destaque dos controles nativos, como checkbox, radio, range e progress, sem trocar o controle por um personalizado.

```css
input[type="checkbox"],
input[type="radio"],
input[type="range"] {
  accent-color: #2563eb;
}
```

```html
<label><input type="checkbox" checked> Pedido pago</label>
<input type="range" min="0" max="100" value="40">
```

O navegador escolhe automaticamente a cor do símbolo (por exemplo, o "check" branco ou preto) para manter o contraste. O controle continua acessível, com foco por teclado e leitor de tela, ao contrário de versões feitas do zero. Não executado, pois depende do navegador.
