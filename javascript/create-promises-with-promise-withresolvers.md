---
title: "Criar uma Promise resolvida de fora com `Promise.withResolvers`"
author: "bw3sley"
slug: "create-promises-with-promise-withresolvers"
tags:
  - javascript
  - promise
  - async
created_at: "2024-06-04"

---

# Criar uma Promise resolvida de fora com `Promise.withResolvers`

`Promise.withResolvers()` devolve, de uma vez, a promise e as funções `resolve` e `reject`. Antes, para resolver a promise **fora** do construtor, era preciso copiar essas funções para variáveis externas.

## Antes

```js
let resolver;
const promessa = new Promise((resolve) => {
  resolver = resolve;
});

resolver(1);
promessa.then((v) => console.log("antigo", v)); // antigo 1
```

## Com `withResolvers`

```js
const { promise, resolve, reject } = Promise.withResolvers();

promise.then((v) => console.log("resolvido", v));
resolve(42);
// resolvido 42
```

Uma promise só se resolve uma vez. Chamar `resolve(99)` depois não muda nada.

## Caso de uso: esperar um evento

Uma fila em que quem pede um pedido espera até alguém entregar:

```js
class Fila {
  #espera = [];

  pegar() {
    const r = Promise.withResolvers();
    this.#espera.push(r);
    return r.promise;
  }

  entregar(valor) {
    this.#espera.shift()?.resolve(valor);
  }
}

const fila = new Fila();
fila.pegar().then((v) => console.log("pedido", v));
fila.entregar({ id: 7 });
// pedido { id: 7 }
```

Quem chama `pegar()` recebe a promise. Quem chama `entregar()` a resolve mais tarde, em outro lugar do código.

## Caso de uso: timeout que pode ser cancelado

```js
function comTimeout(ms) {
  const { promise, resolve, reject } = Promise.withResolvers();
  const timer = setTimeout(() => reject(new Error("timeout")), ms);

  return {
    promise,
    concluir(valor) {
      clearTimeout(timer);
      resolve(valor);
    },
  };
}

const a = comTimeout(50);
a.promise.catch((e) => console.log(e.message)); // timeout (após 50 ms)

const b = comTimeout(50);
b.concluir("pronto");
b.promise.then((v) => console.log(v));          // pronto
```

## Quando **não** usar

Se o trabalho assíncrono começa dentro da própria função, o construtor normal basta. `withResolvers` serve quando o ponto que **cria** a promise é diferente do ponto que a **resolve** (eventos, filas, testes).

## Cuidados

- Disponível no Node 22, Chrome 119, Firefox 121 e Safari 17.4.
- É a mesma promise do construtor. Só muda a forma de obter `resolve` e `reject`.

Executado no Node 26.
