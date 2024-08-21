---
title: "Processar sequências sob demanda com Iterator helpers"
author: "bw3sley"
slug: "process-lazy-sequences-with-iterator-helpers"
tags:
  - javascript
  - iterators
  - generators
created_at: "2024-08-20"

---

# Processar sequências sob demanda com Iterator helpers

Os iteradores ganharam métodos como `map`, `filter`, `take` e `toArray`. Eles são **preguiçosos**: processam um item por vez, só quando alguém pede, e funcionam até em sequências infinitas.

## Exemplo: pegar os 3 primeiros pedidos pares

```js
function* ids() {
  let i = 1;
  while (true) yield i++;      // sequência infinita
}

ids()
  .filter((n) => n % 2 === 0)
  .map((n) => n * 10)
  .take(3)
  .toArray();
// [ 20, 40, 60 ]
```

Com arrays seria impossível: `[...ids()]` nunca terminaria. Aqui o `take(3)` para a leitura.

## Outros métodos

```js
ids().drop(2).take(2).toArray();        // [ 3, 4 ]   pula 2, pega 2
ids().take(5).reduce((a, b) => a + b, 0); // 15
ids().some((n) => n > 3);                // true
ids().take(3).every((n) => n < 4);       // true
ids().find((n) => n > 7);                // 8
Iterator.from([[1, 2], [3]]).flatMap((x) => x).toArray(); // [ 1, 2, 3 ]
```

`Iterator.from()` transforma qualquer iterável (ou objeto com `next()`) em um iterador que tem esses métodos.

## Preguiça de verdade

```js
const it = ids().map((n) => { console.log("calc", n); return n; });
const t = it.take(2);
console.log("antes");
t.toArray();
// antes
// calc 1
// calc 2
```

Nada é calculado até o `toArray()`, e só 2 itens passam pelo `map`.

## Cuidados

- Arrays continuam com o `map` e o `filter` deles, e eles são **imediatos**. `[1, 2].map(...).take` não existe. Para usar os helpers, comece em `.values()`: `[1, 2].values().map(...)`.
- Um iterador é consumido uma vez. Depois de lido, ele não volta ao início.

Executado no Node 26. Os helpers fazem parte do Node 22 em diante.
