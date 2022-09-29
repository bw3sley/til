---
title: "Listar chaves e valores com Object.entries"
author: "bw3sley"
slug: "list-object-pairs-with-object-entries"
tags:
  - javascript
  - objects
created_at: "2022-09-28"

---

# Listar chaves e valores com Object.entries

`Object.entries` retorna pares de chave e valor das propriedades próprias, enumeráveis e de chave string de um objeto.

```js
const user = { name: "Ana", age: 30 };

console.log(Object.entries(user));
// [["name", "Ana"], ["age", 30]]
```
