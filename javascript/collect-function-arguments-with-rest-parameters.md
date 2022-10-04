---
title: "Reunir argumentos de uma função com parâmetros rest"
author: "bw3sley"
slug: "collect-function-arguments-with-rest-parameters"
tags:
  - javascript
  - functions
created_at: "2022-10-03"

---

# Reunir argumentos de uma função com parâmetros rest

Um parâmetro rest reúne os argumentos restantes em um array e deve ser o último parâmetro da função.

```js
function greetAll(greeting, ...names) {
  return names.map((name) => greeting + ", " + name);
}

greetAll("Olá", "Ana", "Bia"); // ["Olá, Ana", "Olá, Bia"]
```
