---
title: "Ler iteráveis assíncronos com `Array.fromAsync`"
author: "bw3sley"
slug: "read-async-iterables-with-array-fromasync"
tags:
  - javascript
  - async
  - array
created_at: "2024-08-01"

---

# Ler iteráveis assíncronos com `Array.fromAsync`

`Array.fromAsync()` cria um array a partir de algo que só se lê com `for await`: um gerador assíncrono, um stream ou uma lista de promises. Antes, você escrevia o laço e o `push` na mão.

## Exemplo: juntar páginas de uma listagem de pedidos

```js
async function* paginas() {
  for (const p of [1, 2, 3]) {
    yield [`p${p}-a`, `p${p}-b`]; // imagine um fetch por página
  }
}

// Antes
const todas = [];
for await (const pagina of paginas()) todas.push(pagina);

// Agora
await Array.fromAsync(paginas());
// [ [ 'p1-a', 'p1-b' ], [ 'p2-a', 'p2-b' ], [ 'p3-a', 'p3-b' ] ]
```

## Função de mapeamento

Como no `Array.from`, o segundo argumento transforma cada item:

```js
await Array.fromAsync(paginas(), (pagina) => pagina.length);
// [ 2, 2, 2 ]
```

## Também aceita promises

```js
await Array.fromAsync([Promise.resolve(1), 2]);
// [ 1, 2 ]
```

## Cuidados

- Ele lê **um item por vez**, em sequência. `Promise.all(lista)` dispara tudo em paralelo. Para uma lista de promises já iniciadas, `Promise.all` costuma ser o certo.
- Se o gerador lançar um erro, a promise rejeita e você perde o que já foi lido:

```js
async function* falha() { yield 1; throw new Error("boom"); }
await Array.fromAsync(falha()); // rejeita com "boom"
```

- Em um gerador infinito, ele nunca termina.

## Suporte

Segundo o `@mdn/browser-compat-data`: Chrome 121, Firefox 115, Safari 16.4 e Node 22.

Executado no Node 26.
