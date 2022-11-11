---
title: "Usar `useLayoutEffect` para medir um elemento antes da pintura"
author: "bw3sley"
slug: "use-uselayouteffect-to-measure-before-paint"
tags:
  - react
  - hooks
  - dom
created_at: "2022-11-11"

---

# Usar `useLayoutEffect` para medir um elemento antes da pintura

`useLayoutEffect` roda depois que o React atualiza o DOM, mas **antes de o navegador pintar a tela**. Serve para medir um elemento e ajustar a posição sem que a pessoa veja um "pulo" no layout, algo que o `useEffect` pode causar porque roda depois da pintura.

```tsx
import { useLayoutEffect, useRef, useState } from "react";

export function Tooltip({ text }: { text: string }) {
  const ref = useRef<HTMLDivElement>(null);
  const [top, setTop] = useState(0);

  useLayoutEffect(() => {
    if (!ref.current) return;

    const { height } = ref.current.getBoundingClientRect();

    setTop(-height - 8); // posiciona acima do botão, usando a altura real
  }, [text]);

  return (
    <div style={{ position: "relative", display: "inline-block" }}>
      <button>Passe o mouse</button>

      <div
        ref={ref}
        style={{ position: "absolute", top, left: 0, background: "#222", color: "#fff" }}
      >
        {text}
      </div>
    </div>
  );
}
```

Com `useEffect`, a tooltip apareceria primeiro na posição inicial e depois mudaria de lugar. Com `useLayoutEffect`, o navegador só pinta o resultado final.

Use com moderação: ele bloqueia a pintura e não roda durante a renderização no servidor.
