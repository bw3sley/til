---
title: "Obter o tipo resolvido de uma Promise com `Awaited`"
author: "bw3sley"
slug: "get-resolved-promise-type-with-awaited"
tags:
  - typescript
  - promises
  - tipos
created_at: "2022-11-30"

---

# Obter o tipo resolvido de uma Promise com `Awaited`

`Awaited<T>` devolve o tipo que uma `Promise` entrega ao ser aguardada com `await`, inclusive quando há Promises aninhadas. Combina bem com `ReturnType` para descobrir o resultado de funções assíncronas.

```ts
type User = { id: number; name: string };

async function fetchUser(): Promise<User> {
  return { id: 1, name: "Ana" };
}

// ReturnType devolve a Promise inteira
type Response = ReturnType<typeof fetchUser>;
// Promise<User>

// Awaited remove a Promise
type Result = Awaited<ReturnType<typeof fetchUser>>;
// User

async function main() {
  const user: Result = await fetchUser();
  console.log(user.name);
}

// funciona com Promises aninhadas e valores comuns
type A = Awaited<Promise<Promise<string>>>; // string
type B = Awaited<number>; // number
type C = Awaited<boolean | Promise<number>>; // boolean | number
```

Útil para reaproveitar o tipo de retorno sem declarar a interface duas vezes:

```ts
async function loadDashboard() {
  const orders = [{ id: 1, total: 120 }];
  const total = orders.reduce((sum, order) => sum + order.total, 0);

  return { orders, total };
}

type Dashboard = Awaited<ReturnType<typeof loadDashboard>>;
// { orders: { id: number; total: number }[]; total: number }
```

Foi adicionado ao TypeScript 4.5.
