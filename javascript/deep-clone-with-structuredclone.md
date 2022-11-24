---
title: "Copiar objetos com `structuredClone`"
author: "bw3sley"
slug: "deep-clone-with-structuredclone"
tags:
  - javascript
  - objetos
  - copia
created_at: "2022-11-24"

---

# Copiar objetos com `structuredClone`

`structuredClone` faz uma **cópia profunda** de um valor, mantendo tipos como `Date`, `Map` e `Set`. Diferente do truque `JSON.parse(JSON.stringify(...))`, que transforma datas em texto e perde conjuntos.

```js
const original = {
  name: "Ana",
  createdAt: new Date("2022-11-24"),
  tags: new Set(["js", "css"]),
  address: { city: "Recife" },
};

const copy = structuredClone(original);

copy.address.city = "Olinda";

console.log(original.address.city); // "Recife" (o original não mudou)
console.log(copy.createdAt instanceof Date); // true
console.log(copy.tags instanceof Set); // true

// Comparação com JSON
const json = JSON.parse(JSON.stringify(original));

console.log(typeof json.createdAt); // "string" (virou texto)
console.log(json.tags); // {} (o Set foi perdido)
```

Funções não podem ser clonadas e geram erro:

```js
try {
  structuredClone({ run() {} });
} catch (error) {
  console.log(error.name); // "DataCloneError"
}
```

Está disponível nos navegadores atuais e no Node.js a partir da versão 17.
