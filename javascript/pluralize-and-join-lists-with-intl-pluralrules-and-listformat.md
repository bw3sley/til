---
title: "Pluralizar e juntar listas com `Intl.PluralRules` e `Intl.ListFormat`"
author: "bw3sley"
slug: "pluralize-and-join-lists-with-intl-pluralrules-and-listformat"
tags:
  - javascript
  - intl
  - i18n

created_at: "2023-02-13"

---

# Pluralizar e juntar listas com `Intl.PluralRules` e `Intl.ListFormat`

Duas APIs do `Intl` resolvem textos que normalmente viram `if` espalhado: plural e lista com "e".

## Plural com `Intl.PluralRules`

```js
const pr = new Intl.PluralRules("pt-BR");

pr.select(0); // "one"
pr.select(1); // "one"
pr.select(2); // "other"
```

Em português, o 0 conta como singular ("0 pedido"). Em outros idiomas a regra muda, e é por isso que a API existe. Uso com texto:

```js
const forms = { one: "pedido", other: "pedidos" };

const label = (n) => `${n} ${forms[pr.select(n)]}`;

label(1); // "1 pedido"
label(3); // "3 pedidos"
```

## Lista com `Intl.ListFormat`

```js
const lf = new Intl.ListFormat("pt-BR", { style: "long", type: "conjunction" });

lf.format(["João"]);                  // "João"
lf.format(["João", "Maria"]);         // "João e Maria"
lf.format(["João", "Maria", "Pedro"]); // "João, Maria e Pedro"
```

Para "ou", use `type: "disjunction"`:

```js
new Intl.ListFormat("pt-BR", { type: "disjunction" })
  .format(["Pix", "boleto", "cartão"]);
// "Pix, boleto ou cartão"
```

Exemplos executados no Node.
