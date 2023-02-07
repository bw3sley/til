---
title: "Formatar tempo relativo com `Intl.RelativeTimeFormat`"
author: "bw3sley"
slug: "format-relative-time-with-intl-relativetimeformat"
tags:
  - javascript
  - intl
  - dates

created_at: "2023-02-07"

---

# Formatar tempo relativo com `Intl.RelativeTimeFormat`

`Intl.RelativeTimeFormat` gera textos como "há 2 horas" ou "em 3 dias" no idioma certo, sem montar frase na mão.

## Pedido criado há algumas horas

```js
const rtf = new Intl.RelativeTimeFormat("pt-BR");

rtf.format(-2, "hour"); // "há 2 horas"
rtf.format(3, "day");   // "em 3 dias"
rtf.format(-1, "day");  // "há 1 dia"
```

Número negativo é passado, positivo é futuro. A unidade vai em inglês e no singular ou plural (`"hour"` ou `"hours"` funcionam).

## Palavras naturais com `numeric: "auto"`

```js
const auto = new Intl.RelativeTimeFormat("pt-BR", { numeric: "auto" });

auto.format(-2, "day"); // "anteontem"
auto.format(-1, "day"); // "ontem"
auto.format(0, "day");  // "hoje"
auto.format(1, "day");  // "amanhã"
```

## Atenção

Ele só formata. Calcular a diferença (por exemplo, entre a data do pedido e agora) e escolher a unidade continua sendo trabalho seu.

Exemplos executados no Node.
