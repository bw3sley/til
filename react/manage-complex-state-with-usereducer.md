---
title: "Gerenciar estado com várias ações com useReducer"
author: "bw3sley"
slug: "manage-complex-state-with-usereducer"
tags:
  - react
  - hooks
created_at: "2022-06-13"

---

# Gerenciar estado com várias ações com useReducer

`useReducer` guarda o estado e as regras de atualização em uma função pura, `reducer`. Atualizações complexas ficam em um só lugar, e o componente só descreve o que aconteceu.

```tsx
import { useReducer } from "react";

type Item = { sku: string; quantity: number };

type Action =
  | { type: "add"; sku: string }
  | { type: "remove"; sku: string }
  | { type: "clear" };

function cartReducer(state: Item[], action: Action): Item[] {
  switch (action.type) {
    case "add": {
      const found = state.find((item) => item.sku === action.sku);

      return found
        ? state.map((item) =>
            item.sku === action.sku ? { ...item, quantity: item.quantity + 1 } : item
          )
        : [...state, { sku: action.sku, quantity: 1 }];
    }
    case "remove":
      return state.filter((item) => item.sku !== action.sku);
    case "clear":
      return [];
  }
}

export function Cart() {
  const [items, dispatch] = useReducer(cartReducer, []);

  return (
    <>
      <button onClick={() => dispatch({ type: "add", sku: "A" })}>Adicionar A</button>
      <button onClick={() => dispatch({ type: "clear" })}>Limpar</button>
      <p>{items.length} itens diferentes</p>
    </>
  );
}
```

Use `useReducer` quando vários valores mudam juntos ou quando a próxima etapa depende da anterior. Para um valor simples, `useState` basta. Não executado aqui.
