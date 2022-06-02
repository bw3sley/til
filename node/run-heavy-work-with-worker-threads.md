---
title: "Executar trabalho pesado com worker_threads"
author: "bw3sley"
slug: "run-heavy-work-with-worker-threads"
tags:
  - node
  - performance
created_at: "2022-06-01"

---

# Executar trabalho pesado com worker_threads

O Node roda o JavaScript em uma única thread, então um cálculo longo trava o servidor. Com `worker_threads`, o trabalho vai para outra thread.

```js
import { Worker, isMainThread, parentPort, workerData } from "node:worker_threads";

if (isMainThread) {
  const worker = new Worker(new URL(import.meta.url), { workerData: { n: 35 } });

  worker.on("message", (result) => console.log("fib", result));
  worker.on("error", console.error);
} else {
  const fib = (n) => (n < 2 ? n : fib(n - 1) + fib(n - 2));

  parentPort.postMessage(fib(workerData.n));
}
```

Saída:

```text
fib 9227465
```

O mesmo arquivo serve de principal e de worker, separados por `isMainThread`. Os dados vão com `workerData` e voltam com `postMessage`. Para I/O (rede e disco), o Node já é assíncrono: workers valem para cálculo que consome CPU.
