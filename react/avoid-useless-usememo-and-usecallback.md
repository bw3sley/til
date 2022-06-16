---
title: "Saber quando não usar useMemo e useCallback"
author: "bw3sley"
slug: "avoid-useless-usememo-and-usecallback"
tags:
  - react
  - performance
created_at: "2022-06-15"

---

# Saber quando não usar useMemo e useCallback

`useMemo` guarda o resultado de um cálculo e `useCallback` guarda uma função entre renderizações. Os dois têm custo, então só ajudam em dois casos.

```tsx
import { memo, useCallback, useMemo, useState } from "react";

type Order = { id: number; total: number };

const OrderRow = memo(function OrderRow({ order, onPay }: { order: Order; onPay: (id: number) => void }) {
  return <button onClick={() => onPay(order.id)}>Pagar {order.id}</button>;
});

export function Orders({ orders }: { orders: Order[] }) {
  const [filter, setFilter] = useState("");

  // 1) Cálculo realmente caro
  const total = useMemo(() => orders.reduce((sum, o) => sum + o.total, 0), [orders]);

  // 2) Função passada para um componente com memo
  const pay = useCallback((id: number) => console.log("pagar", id), []);

  return (
    <>
      <input value={filter} onChange={(e) => setFilter(e.target.value)} />
      <p>Total: {total}</p>
      {orders.map((order) => <OrderRow key={order.id} order={order} onPay={pay} />)}
    </>
  );
}
```

Quando usar:

- `useMemo` para cálculos pesados ou para manter a mesma referência de um objeto passado como dependência.
- `useCallback` quando a função é passada para um filho envolvido em `memo`; sem isso, a função nova a cada render anula o `memo`.

Quando **não** usar: somas pequenas, funções passadas a elementos comuns como `<button>` ou "por garantia". Medir antes costuma mostrar que o ganho é zero. Não executado aqui.
