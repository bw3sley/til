---
title: "Ler e definir estilos com css(), width() e height()"
author: "bw3sley"
slug: "read-and-set-styles-with-css-width-and-height"
tags:
  - jquery
  - dom
created_at: "2023-09-26"

---

# Ler e definir estilos com css(), width() e height()

`.css()` lê o estilo **calculado** pelo navegador e escreve estilos em linha. Aceita um nome de propriedade, um par nome/valor ou um objeto.

```js
const field = $("#name");

field.css({ width: "100px", color: "red" });

field.css("color");              // "rgb(255, 0, 0)" (valor calculado)

field.css("fontSize", "12px");
field.css("font-size");          // "12px" (aceita camelCase e kebab-case)

field.width();                   // 100 (número, sem "px")
```

Os métodos de dimensão devolvem números e consideram partes diferentes da caixa:

- `.width()` e `.height()`: só o conteúdo.
- `.innerWidth()`: conteúdo mais padding.
- `.outerWidth()`: conteúdo, padding e borda. Com `true`, inclui também a margem.

```js
$("#panel").outerWidth(true);
```

No JS puro, o equivalente é `getComputedStyle(elemento).color` para leitura e `elemento.style.color` para escrita. A leitura de dimensões depende do layout do navegador, então os valores de `outerWidth` não foram executados.
