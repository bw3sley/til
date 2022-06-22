---
title: "Evitar key com índice e renderizações com React.memo"
author: "bw3sley"
slug: "avoid-index-as-key-and-rerenders-with-memo"
tags:
  - react
  - performance
created_at: "2022-06-22"

---

# Evitar key com índice e renderizações com React.memo

Usar o índice como `key` funciona até a lista ser reordenada, filtrada ou receber itens no começo. Aí o React reaproveita o estado do componente errado.

```tsx
// Problemático: a key é a posição
{orders.map((order, index) => (
  <OrderItem key={index} order={order} />
))}

// Correto: uma identidade estável do dado
{orders.map((order) => (
  <OrderItem key={order.id} order={order} />
))}
```

Se o item `Pedido 1` tem um campo de anotação digitada e um novo pedido entra no topo, com `key={index}` o texto digitado fica no item errado, pois a key `0` agora é outro pedido.

`React.memo` evita renderizar de novo um componente quando as props são iguais:

```tsx
import { memo } from "react";

const OrderItem = memo(function OrderItem({ order }: { order: { id: number; customer: string } }) {
  console.log("renderizou", order.id);
  return <li>{order.customer}</li>;
});
```

A comparação é rasa: um objeto ou função novo a cada render faz o `memo` perder o efeito. Não executado aqui.
