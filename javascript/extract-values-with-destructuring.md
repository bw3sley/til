---
title: "Extrair valores de objetos e arrays com desestruturação"
author: "bw3sley"
slug: "extract-values-with-destructuring"
tags:
  - javascript
created_at: "2022-12-30"

---

# Extrair valores de objetos e arrays com desestruturação

A desestruturação permite atribuir propriedades de um objeto ou posições de um array a variáveis. Em objetos, também é possível renomear a variável e definir um valor padrão.

```js
const person = { name: "Ana" };
const { name: firstName, age = 18 } = person;
const [first, second] = ["a", "b"];

// firstName: "Ana", age: 18, first: "a", second: "b"
```

O valor padrão é usado quando a propriedade é `undefined` ou está ausente.
