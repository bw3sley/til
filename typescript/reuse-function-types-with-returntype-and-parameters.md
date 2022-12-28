---
title: "Reaproveitar tipos de funções com ReturnType e Parameters"
author: "bw3sley"
slug: "reuse-function-types-with-returntype-and-parameters"
tags:
  - typescript
  - utility-types
created_at: "2022-12-28"

---

# Reaproveitar tipos de funções com ReturnType e Parameters

`ReturnType` extrai o tipo de retorno de uma função e `Parameters` extrai a tupla com o tipo dos argumentos. Assim, o tipo acompanha a função sem ser escrito duas vezes.

```ts
function createOrder(customerId: string, items: string[]) {
  return { id: 1, customerId, items, paid: false };
}

type Order = ReturnType<typeof createOrder>;
// { id: number; customerId: string; items: string[]; paid: boolean }

type CreateOrderArgs = Parameters<typeof createOrder>;
// [customerId: string, items: string[]]

function logOrder(...args: CreateOrderArgs): Order {
  console.log("Criando pedido para", args[0]);
  return createOrder(...args);
}
```

Se a função mudar, `Order` e `CreateOrderArgs` mudam junto. É necessário usar `typeof`, pois os dois utilitários recebem um tipo, não o valor da função.
