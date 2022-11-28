---
title: "Verificar propriedades próprias com `Object.hasOwn`"
author: "bw3sley"
slug: "check-own-property-with-object-hasown"
tags:
  - javascript
  - objetos
created_at: "2022-11-28"

---

# Verificar propriedades próprias com `Object.hasOwn`

`Object.hasOwn(obj, chave)` confere se a propriedade pertence **ao próprio objeto**, sem olhar a cadeia de protótipos. É a forma moderna e mais segura de `obj.hasOwnProperty(chave)`.

```js
const base = { role: "admin" };
const user = Object.create(base); // herda "role" de base
user.name = "Ana";

console.log(Object.hasOwn(user, "name")); // true (é do próprio objeto)
console.log(Object.hasOwn(user, "role")); // false (veio do protótipo)
console.log("role" in user); // true (o "in" também olha o protótipo)
```

Com objetos criados sem protótipo, `hasOwnProperty` nem existe:

```js
const dictionary = Object.create(null);
dictionary.apple = 1;

try {
  dictionary.hasOwnProperty("apple");
} catch (error) {
  console.log(error.name); // "TypeError"
}

console.log(Object.hasOwn(dictionary, "apple")); // true
```

`Object.hasOwn` funciona nos dois casos e não pode ser sobrescrito por uma propriedade chamada `hasOwnProperty` dentro do objeto.
