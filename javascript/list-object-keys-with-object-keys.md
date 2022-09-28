---
title: "Listar chaves de um objeto com Object.keys"
author: "bw3sley"
slug: "list-object-keys-with-object-keys"
tags:
  - javascript
  - objects
created_at: "2022-09-28"

---

# Listar chaves de um objeto com Object.keys

`Object.keys` retorna um array com os nomes das propriedades próprias, enumeráveis e de chave string de um objeto.

```js
const user = { name: "Ana", age: 30 };

console.log(Object.keys(user)); // ["name", "age"]
```
