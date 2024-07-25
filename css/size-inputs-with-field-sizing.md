---
title: "Ajustar o tamanho de campos ao conteúdo com `field-sizing`"
author: "bw3sley"
slug: "size-inputs-with-field-sizing"
tags:
  - css
  - forms
  - layout
created_at: "2024-07-25"

---

# Ajustar o tamanho de campos ao conteúdo com `field-sizing`

Um `<textarea>` tem altura fixa e rola quando o texto passa do limite. Para crescer conforme se digita, era preciso JavaScript. O `field-sizing: content` faz o campo se ajustar ao conteúdo, só com CSS.

## Textarea que cresce

```css
textarea {
  field-sizing: content;
  min-height: 3lh;     /* pelo menos 3 linhas */
  max-height: 10lh;    /* depois disso, rola */
}
```

```html
<label>
  Observações do pedido
  <textarea></textarea>
</label>
```

- `field-sizing: content` ajusta o tamanho ao texto.
- `lh` é a unidade "altura de uma linha". Combinada com `min-height` e `max-height`, limita o crescimento entre 3 e 10 linhas.

O valor padrão é `fixed`, o comportamento tradicional.

## Input que acompanha o texto

```css
input.etiqueta {
  field-sizing: content;
  min-width: 6ch;
}
```

O campo começa estreito e se alarga ao digitar. Útil para campos de edição "inline", como renomear uma coluna de uma tabela.

## `select` que se ajusta à opção

```css
select {
  field-sizing: content;
}
```

Sem isso, o `select` tem a largura da **maior** opção. Com `content`, ele se ajusta à opção escolhida no momento.

## Sem JavaScript

O truque antigo era:

```js
textarea.addEventListener("input", () => {
  textarea.style.height = "auto";
  textarea.style.height = textarea.scrollHeight + "px";
});
```

Com `field-sizing`, o JavaScript some, e o navegador cuida do ajuste.

## Cuidados

- Sempre defina `max-height` ou `max-width`. Sem limite, um texto longo estoura a página.
- Compatibilidade: Chrome 123. Safari 26.2 e Firefox 152 ainda chegaram depois. Onde não existe, o campo mantém o tamanho fixo, sem quebrar nada.
- Para suporte total em produção, mantenha o script antigo como alternativa, ativando-o só se `CSS.supports("field-sizing", "content")` for falso.

```js
if (!CSS.supports("field-sizing", "content")) {
  // código antigo com scrollHeight
}
```

Os exemplos de CSS não foram executados em navegador. A compatibilidade vem do `browser-compat-data`.
