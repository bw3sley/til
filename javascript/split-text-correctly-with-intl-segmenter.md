---
title: "Dividir texto corretamente com `Intl.Segmenter`"
author: "bw3sley"
slug: "split-text-correctly-with-intl-segmenter"
tags:
  - javascript
  - intl
  - unicode
created_at: "2024-11-25"

---

# Dividir texto corretamente com `Intl.Segmenter`

O `Intl.Segmenter` divide um texto em letras, palavras ou frases respeitando as regras do idioma. Contar com `.length` ou `split("")` erra com emojis e acentos.

## O problema

```js
const texto = "José 👨‍👩‍👧 ação";

texto.length;        // 18
[...texto].length;   // 15 (conta pontos de código)
```

O emoji de família é um único símbolo para quem lê, mas são vários pontos de código ligados.

## Contando o que a pessoa enxerga

```js
const seg = new Intl.Segmenter("pt-BR", { granularity: "grapheme" });
[...seg.segment(texto)].length; // 11
```

## Palavras

```js
const palavras = new Intl.Segmenter("pt-BR", { granularity: "word" });

[...palavras.segment("Olá, mundo! São 2 pedidos.")]
  .filter((s) => s.isWordLike)
  .map((s) => s.segment);
// ["Olá", "mundo", "São", "2", "pedidos"]
```

O `isWordLike` ignora espaços e pontuação.

## Frases

```js
const frases = new Intl.Segmenter("pt-BR", { granularity: "sentence" });
[...frases.segment("Pedido pago. Enviado hoje? Sim!")].length; // 3
```

Cada parte mantém o espaço final.

## Idiomas sem espaços

```js
const ja = new Intl.Segmenter("ja", { granularity: "word" });
[...ja.segment("今日は晴れ")].map((s) => s.segment);
// ["今日", "は", "晴れ"]
```

## Exemplo útil: limitar um nome sem cortar uma letra no meio

```js
function cortar(texto, max) {
  const seg = new Intl.Segmenter("pt-BR", { granularity: "grapheme" });
  return [...seg.segment(texto)].slice(0, max).map((s) => s.segment).join("");
}
```

`texto.slice(0, max)` poderia quebrar um emoji ou uma letra com acento combinado.

## Acentos combinados

`"e\u0301"` (um `e` mais o acento) tem `.length` 2, mas 1 grafema. Também dá para resolver com `.normalize("NFC")`, que junta em um caractere só.

## Suporte

Segundo o `@mdn/browser-compat-data`: Chrome 87, Firefox 125, Safari 14.1 e Node.js 16.

Executado no Node.js 26: todos os resultados acima. A função `cortar` foi escrita para o exemplo e não foi executada.
