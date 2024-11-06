---
title: "Validar URLs sem `try/catch` com `URL.canParse()`"
author: "bw3sley"
slug: "validate-urls-without-try-catch-with-url-canparse"
tags:
  - javascript
  - url
created_at: "2024-11-06"

---

# Validar URLs sem `try/catch` com `URL.canParse()`

Para saber se um texto é uma URL válida, o `new URL()` lança um erro. `URL.canParse()` devolve só `true` ou `false`.

## Antes

```js
function ehUrl(texto) {
  try {
    new URL(texto);
    return true;
  } catch {
    return false;
  }
}
```

## Agora

```js
URL.canParse("https://loja.com/pedidos?id=1"); // true
URL.canParse("loja.com");                      // false (falta o protocolo)
URL.canParse("/pedidos");                      // false
```

## URL relativa com base

O segundo argumento é a base, a mesma ideia do `new URL(url, base)`:

```js
URL.canParse("/pedidos", "https://loja.com"); // true
```

## Exemplo: validar o webhook de uma loja

```js
function lerWebhook(config) {
  if (!URL.canParse(config.webhookUrl)) {
    throw new Error(`Webhook inválido: ${config.webhookUrl}`);
  }
  return new URL(config.webhookUrl);
}
```

## Cuidados

- Ele valida a **sintaxe**, não se o endereço existe nem se responde.
- `"javascript:alert(1)"` também é uma URL válida. Se for usar o link em um `href` ou em um redirecionamento, confira o `protocol` (`http:` ou `https:`).
- Quando você já precisa do objeto, `URL.parse()` (mais novo) devolve a `URL` ou `null`, sem lançar erro.

## Suporte

Segundo o `@mdn/browser-compat-data`: Chrome 120, Firefox 115, Safari 17 e Node.js 19.9. Na linha 18, aparece também no 18.17.

Executado no Node.js 26: os quatro resultados acima, incluindo o caso com base. A função `lerWebhook` foi escrita para o exemplo e não foi executada.
