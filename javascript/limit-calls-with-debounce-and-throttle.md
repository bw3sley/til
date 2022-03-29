---
title: "Limitar chamadas com debounce e throttle"
author: "bw3sley"
slug: "limit-calls-with-debounce-and-throttle"
tags:
  - javascript
  - performance
created_at: "2022-03-29"

---

# Limitar chamadas com debounce e throttle

`debounce` espera a pessoa parar de disparar o evento antes de executar. `throttle` executa no máximo uma vez a cada intervalo.

```js
function debounce(fn, ms) {
  let id;
  return (...args) => {
    clearTimeout(id);
    id = setTimeout(() => fn(...args), ms);
  };
}

function throttle(fn, ms) {
  let last = 0;
  return (...args) => {
    const now = Date.now();
    if (now - last >= ms) {
      last = now;
      fn(...args);
    }
  };
}
```

Testando com chamadas rápidas:

```js
const calls = [];

const search = debounce((term) => calls.push("d:" + term), 50);
search("a"); search("ab"); search("abc");   // só a última roda, após 50 ms

const scroll = throttle((n) => calls.push("t:" + n), 100);
scroll(1); scroll(2); scroll(3);            // só a primeira roda
// 120 ms depois:
scroll(4);                                  // roda de novo

// calls: ["d:abc", "t:1", "t:4"]
```

- **debounce:** busca enquanto digita (só envia quando a pessoa para de digitar).
- **throttle:** `scroll` e `resize` (executa de tempos em tempos enquanto o evento continua).
