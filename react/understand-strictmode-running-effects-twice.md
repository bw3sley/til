---
title: "Entender por que o `useEffect` roda duas vezes no `StrictMode`"
author: "bw3sley"
slug: "understand-strictmode-running-effects-twice"
tags:
  - react
  - hooks
  - strictmode
created_at: "2022-04-07"

---

# Entender por que o `useEffect` roda duas vezes no `StrictMode`

No React 18, em **desenvolvimento**, o `StrictMode` monta o componente, desmonta e monta de novo para testar se o efeito tem uma limpeza correta. Em produção isso não acontece. Se o efeito duplica uma inscrição ou uma conexão, o problema é a ausência do `return`.

```tsx
import { StrictMode, useEffect, useState } from "react";
import { createRoot } from "react-dom/client";

function Clock() {
  const [time, setTime] = useState(() => new Date().toLocaleTimeString());

  useEffect(() => {
    console.log("inicia o timer");

    const intervalId = setInterval(() => {
      setTime(new Date().toLocaleTimeString());
    }, 1000);

    return () => {
      console.log("limpa o timer");
      clearInterval(intervalId);
    };
  }, []);

  return <p>{time}</p>;
}

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <Clock />
  </StrictMode>,
);
```

No console de desenvolvimento aparece: `inicia o timer`, `limpa o timer`, `inicia o timer`. Como a limpeza existe, no final há um único timer ativo.

Sem o `clearInterval`, o segundo `setInterval` ficaria somado ao primeiro, e o relógio ficaria com dois timers.
