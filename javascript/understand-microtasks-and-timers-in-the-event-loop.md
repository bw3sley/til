---
title: "Entender a ordem entre microtasks e timers no event loop"
author: "bw3sley"
slug: "understand-microtasks-and-timers-in-the-event-loop"
tags:
  - javascript
  - event-loop
  - promises
created_at: "2023-12-18"

---

# Entender a ordem entre microtasks e timers no event loop

O JavaScript roda uma coisa por vez. Quando há código esperando, ele segue uma ordem fixa: primeiro o código síncrono, depois as **microtasks**, depois os timers.

## Quem sai primeiro?

```js
console.log("1 síncrono");

setTimeout(() => console.log("4 setTimeout 0"), 0);

Promise.resolve().then(() => console.log("2 promise.then"));

queueMicrotask(() => console.log("3 queueMicrotask"));

console.log("1b síncrono de novo");
```

Saída:

```text
1 síncrono
1b síncrono de novo
2 promise.then
3 queueMicrotask
4 setTimeout 0
```

- O código síncrono termina primeiro, inclusive o que vem depois do `setTimeout` no arquivo.
- Em seguida, **todas** as microtasks (`.then` de promises e `queueMicrotask`), na ordem em que foram agendadas.
- Só então vêm os timers, mesmo com atraso `0`.

## Por que isso importa

```js
async function salvar() {
  console.log("a");
  await Promise.resolve();
  console.log("c");
}

salvar();
console.log("b");
// a, b, c
```

O que vem depois de um `await` roda como microtask. Por isso o `b` aparece antes do `c`, mesmo sem nenhum atraso.

## Armadilha: microtask que agenda microtask

```js
function loop() {
  queueMicrotask(loop);
}
loop();
```

Como as microtasks rodam todas antes de qualquer timer ou da renderização, um ciclo assim trava a página: o timer e a tela nunca chegam a rodar.

## Só no Node

No Node existe também `process.nextTick`, que roda **antes** das microtasks das promises. Já a ordem entre `setTimeout(fn, 0)` e `setImmediate` no módulo principal não é garantida, então não dependa dela.

Exemplo executado no Node.
