---
title: "Usar `useDeferredValue` para adiar uma renderização cara"
author: "bw3sley"
slug: "use-usedeferredvalue-to-delay-expensive-render"
tags:
  - react
  - hooks
  - performance
created_at: "2022-03-31"

---

# Usar `useDeferredValue` para adiar uma renderização cara

`useDeferredValue` devolve uma cópia de um valor que "fica para trás" enquanto o React atualiza a interface urgente. Diferente do `useTransition`, você não controla a atualização de estado: basta **adiar o valor recebido**, como uma prop ou um estado que você não consegue envolver em `startTransition`.

```tsx
import { memo, useDeferredValue, useState } from "react";

const SlowList = memo(function SlowList({ text }: { text: string }) {
  const items = Array.from({ length: 2000 }, (_, index) => (
    <li key={index}>
      {text} - item {index + 1}
    </li>
  ));

  return <ul>{items}</ul>;
});

export function SearchPage() {
  const [text, setText] = useState("");
  const deferredText = useDeferredValue(text);

  const isStale = text !== deferredText;

  return (
    <div>
      <input value={text} onChange={(event) => setText(event.target.value)} />

      <div style={{ opacity: isStale ? 0.5 : 1 }}>
        <SlowList text={deferredText} />
      </div>
    </div>
  );
}
```

O input usa `text` e responde na hora. A lista usa `deferredText` e só renderiza com o valor novo quando o React tiver tempo. O `memo` evita que a lista renderize de novo enquanto o valor adiado ainda não mudou.
