---
title: "Buscar dados no servidor com React Server Components"
author: "bw3sley"
slug: "fetch-data-on-the-server-with-server-components"
tags:
  - react
  - nextjs
created_at: "2023-11-21"

---

# Buscar dados no servidor com React Server Components

No App Router do Next.js 13, que ficou estável na versão 13.4 em maio de 2023, os componentes são Server Components por padrão. Eles rodam só no servidor e podem ser `async`.

```tsx
// app/orders/page.tsx (Server Component)
type Order = { id: number; customer: string; total: number };

async function getOrders(): Promise<Order[]> {
  const response = await fetch("https://api.example.com/orders");
  return response.json();
}

export default async function OrdersPage() {
  const orders = await getOrders();

  return (
    <ul>
      {orders.map((order) => (
        <li key={order.id}>
          {order.customer}: R$ {order.total}
        </li>
      ))}
    </ul>
  );
}
```

Não há `useEffect` nem estado: os dados chegam já no HTML. O código desse componente, incluindo bibliotecas e segredos usados nele, não vai para o navegador.

Para usar `useState`, eventos ou APIs do navegador, o componente precisa ser marcado com `"use client"` na primeira linha:

```tsx
"use client";

import { useState } from "react";

export function PayButton() {
  const [paid, setPaid] = useState(false);
  return <button onClick={() => setPaid(true)}>{paid ? "Pago" : "Pagar"}</button>;
}
```

Os exemplos do Next não foram executados aqui.
