---
title: "Usar `useRef` para guardar um valor sem renderizar de novo"
author: "bw3sley"
slug: "use-useref-to-store-values-without-rerender"
tags:
  - react
  - hooks
  - ref
created_at: "2022-11-14"

---

# Usar `useRef` para guardar um valor sem renderizar de novo

`useRef` cria um objeto `{ current }` que **mantém o valor entre renderizações**, mas alterar `current` **não** causa uma nova renderização. Ele serve para dois casos: guardar um valor que a tela não exibe (como um id de timer) e acessar um elemento do DOM.

```tsx
import { useRef, useState } from "react";

export function Stopwatch() {
  const [seconds, setSeconds] = useState(0);
  const intervalRef = useRef<number | null>(null);
  const renderCountRef = useRef(0);

  renderCountRef.current += 1; // muda sem causar render

  function handleStart() {
    if (intervalRef.current !== null) return;

    intervalRef.current = window.setInterval(() => {
      setSeconds((current) => current + 1);
    }, 1000);
  }

  function handleStop() {
    if (intervalRef.current === null) return;

    window.clearInterval(intervalRef.current);
    intervalRef.current = null;
  }

  return (
    <div>
      <p>Tempo: {seconds}s</p>
      <p>Renders: {renderCountRef.current}</p>

      <button onClick={handleStart}>Iniciar</button>
      <button onClick={handleStop}>Parar</button>
    </div>
  );
}
```

- `seconds` é **estado**: aparece na tela, então precisa renderizar de novo.
- `intervalRef` é **ref**: o id do timer só precisa ser lembrado para parar depois.
- `renderCountRef` mostra que mudar o ref não renderiza: o contador só avança porque `seconds` muda.

Evite ler ou escrever `ref.current` durante a renderização para decidir o que mostrar; faça isso em eventos e efeitos.
