---
title: "Mostrar o teclado certo no celular com `inputmode`"
author: "bw3sley"
slug: "show-the-right-mobile-keyboard-with-inputmode"
tags:
  - html
  - forms
  - mobile
created_at: "2024-10-11"

---

# Mostrar o teclado certo no celular com `inputmode`

O atributo `inputmode` sugere ao celular **qual teclado virtual** mostrar em um campo, sem mudar a validação nem o tipo do campo.

## Exemplo: campos de um formulário de pedido

```html
<!-- Código do pedido: só dígitos -->
<input type="text" inputmode="numeric" pattern="\d*" name="codigo">

<!-- Valor com vírgula decimal -->
<input type="text" inputmode="decimal" name="valor">

<!-- Telefone -->
<input type="text" inputmode="tel" name="telefone">

<!-- Busca: a tecla de enviar vira "Buscar" -->
<input type="text" inputmode="search" name="q">
```

## Valores

- `numeric`: só os dígitos de 0 a 9.
- `decimal`: dígitos e o separador decimal do idioma do usuário (`,` ou `.`).
- `tel`: teclado de telefone, com `*` e `#`.
- `email`: inclui o `@`.
- `url`: destaca o `/`.
- `search`: otimizado para busca.
- `none`: nenhum teclado virtual (para quando a página tem o próprio teclado).
- `text`: o padrão.

## Por que não usar `type="number"`?

O `type="number"` é pensado para valores que sobem e descem com setas. Para códigos que só têm dígitos, como CEP, CPF ou o código de um pedido, ele causa problemas: aceita `e` e `-` e mostra as setas de incremento. Um `type="text"` com `inputmode="numeric"` e `pattern` abre o teclado numérico e mantém o texto como está. O MDN dá exatamente esse conselho para códigos postais e números de cartão.

## Cuidados

- O `inputmode` é só uma **dica**. O navegador pode ignorá-la, e o teclado de um desktop não muda.
- Ele **não valida** nada. Para validar, use `pattern`, `required` e validação no servidor.
- Para e-mail, telefone e URL, o `type` correto (`email`, `tel`, `url`) valida e já abre o teclado certo. Use `inputmode` quando o `type` não servir.
- Combine com `autocomplete` e `enterkeyhint` para melhorar o fluxo.

## Suporte

Segundo o `@mdn/browser-compat-data`: Chrome 66, Firefox 95 e Safari 12.1.

Não executado: o efeito é visual, no teclado de um celular. Os trechos seguem a documentação do MDN.
