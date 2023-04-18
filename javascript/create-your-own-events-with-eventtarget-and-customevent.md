---
title: "Criar eventos próprios com `EventTarget` e `CustomEvent`"
author: "bw3sley"
slug: "create-your-own-events-with-eventtarget-and-customevent"
tags:
  - javascript
  - events
  - eventtarget
created_at: "2023-04-17"

---

# Criar eventos próprios com `EventTarget` e `CustomEvent`

`EventTarget` e `CustomEvent` permitem criar eventos próprios sem biblioteca, tanto no navegador quanto no Node.

## Carrinho que avisa quando um item entra

```js
class Carrinho extends EventTarget {
  #itens = [];

  adicionar(item) {
    this.#itens.push(item);
    this.dispatchEvent(
      new CustomEvent("item-adicionado", {
        detail: { item, total: this.#itens.length },
      })
    );
  }
}

const carrinho = new Carrinho();

const ouvinte = (e) => console.log("ouviu:", e.detail);
carrinho.addEventListener("item-adicionado", ouvinte);

carrinho.adicionar("Teclado");
// ouviu: { item: 'Teclado', total: 1 }
```

O dado extra vai em `detail`, e quem escuta lê em `e.detail`.

## Parar de escutar

```js
carrinho.removeEventListener("item-adicionado", ouvinte);
carrinho.adicionar("Mouse"); // nada é impresso
```

Para remover, é preciso passar a mesma função usada no `addEventListener`. Uma função anônima nova não funciona.

## Escutar só uma vez

```js
carrinho.addEventListener(
  "item-adicionado",
  (e) => console.log("uma vez", e.detail.item),
  { once: true }
);

carrinho.adicionar("Monitor"); // uma vez Monitor
carrinho.adicionar("Cabo");    // nada
```

## Detalhes

```js
const ev = new CustomEvent("x", { detail: 1 });
ev instanceof Event; // true
```

## Diferença para o `EventEmitter` do Node

`EventTarget` é o padrão da web e funciona igual no navegador e no Node. O `EventEmitter` é exclusivo do Node e tem métodos como `on` e `emit`.

Exemplos executados no Node.
