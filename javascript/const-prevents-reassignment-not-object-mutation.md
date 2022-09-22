---
title: "Entender o que const impede em um objeto"
author: "bw3sley"
slug: "const-prevents-reassignment-not-object-mutation"
tags:
  - javascript
  - objects
created_at: "2022-09-22"

---

# Entender o que const impede em um objeto

`const` impede atribuir outro valor à variável, mas não torna as propriedades do objeto imutáveis.

```js
const user = { name: "Ana" };

user.name = "Bia"; // permitido
// user = { name: "Caio" }; // erro: não é possível reatribuir
```

Em TypeScript, `as const` é um recurso de tipagem diferente: ele preserva valores literais e marca propriedades como `readonly` no tipo.
