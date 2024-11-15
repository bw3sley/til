---
title: "Mostrar feedback imediato com `useOptimistic`"
author: "bw3sley"
slug: "show-instant-feedback-with-use-optimistic"
tags:
  - react
  - hooks
  - react-19
created_at: "2024-11-15"

---

# Mostrar feedback imediato com `useOptimistic`

O `useOptimistic` (React 19) mostra na tela o resultado **esperado** de uma ação enquanto o servidor ainda responde. Se a ação terminar, o valor real assume; se falhar, a tela volta ao que era.

## Exemplo: lista de pedidos

```jsx
import { useOptimistic, useState, useTransition, startTransition } from "react";

function Pedidos({ salvarPedido }) {
  const [pedidos, setPedidos] = useState(["#1"]);
  const [otimista, adicionar] = useOptimistic(
    pedidos,
    (atual, novo) => [...atual, `${novo} (enviando...)`]
  );
  const [, iniciar] = useTransition();

  function enviar(novo) {
    iniciar(async () => {
      adicionar(novo);                        // aparece na hora
      await salvarPedido(novo);               // chamada ao servidor
      startTransition(() => setPedidos((a) => [...a, novo])); // valor real
    });
  }

  return (
    <>
      <button onClick={() => enviar("#2")}>Criar pedido</button>
      <ul>{otimista.map((p) => <li key={p}>{p}</li>)}</ul>
    </>
  );
}
```

O fluxo, na ordem:

1. A tela mostra `#1`.
2. Ao clicar, aparece `#1, #2 (enviando...)` na hora.
3. Quando a ação termina, a tela mostra `#1, #2`.

## Regras

- O estado otimista só vale **dentro de uma transição ou ação**. Fora dela, o React avisa.
- O primeiro argumento é o valor real. Quando ele muda, o otimista é recalculado a partir dele.
- O segundo é uma função que diz como aplicar o valor otimista.

## Pegadinha: `setState` depois do `await`

Depois de um `await`, o React deixa de saber que o código ainda está na transição. Se você chamar o `setPedidos` direto, ele pode renderizar um estado intermediário. No teste, a lista chegou a mostrar o pedido duplicado (`#1, #2, #2 (enviando...)`) por um instante. Envolver o `setPedidos` em `startTransition`, como no exemplo, corrigiu.

## Quando usar

Curtir, adicionar ao carrinho, enviar mensagem: ações em que a chance de sucesso é alta e a espera incomodaria.

## Teste

Executado com React 19 e jsdom: o fluxo de três passos acima e a versão sem `startTransition`, que mostrou o item duplicado. O comportamento em caso de **falha** da ação não foi executado.
