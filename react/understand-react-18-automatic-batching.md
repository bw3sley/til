---
title: "Entender o batching automático do React 18"
author: "bw3sley"
slug: "understand-react-18-automatic-batching"
tags:
  - react
  - estado
  - performance
created_at: "2022-04-05"

---

# Entender o batching automático do React 18

Desde o React 18, várias atualizações de estado são agrupadas em **uma única renderização**, mesmo dentro de `setTimeout`, `Promise` e `fetch`. No React 17, o agrupamento acontecia apenas dentro de eventos do React.

```tsx
import { useState } from "react";

export function Profile() {
  const [name, setName] = useState("");
  const [loading, setLoading] = useState(false);
  const [renders, setRenders] = useState(0);

  console.log("render"); // aparece uma vez por atualização agrupada

  async function handleLoad() {
    setLoading(true);

    await new Promise((resolve) => setTimeout(resolve, 1000));

    // No React 17 essas três linhas gerariam 3 renders.
    // No React 18, geram apenas 1.
    setName("Maria");
    setLoading(false);
    setRenders((current) => current + 1);
  }

  return (
    <div>
      <button onClick={handleLoad} disabled={loading}>
        Carregar
      </button>

      <p>Nome: {name}</p>
      <p>Cargas concluídas: {renders}</p>
    </div>
  );
}
```

Para o raro caso em que você precisa que a tela seja atualizada na hora, existe `flushSync`:

```tsx
import { flushSync } from "react-dom";

flushSync(() => {
  setName("Maria"); // renderiza imediatamente
});
setLoading(false); // renderiza em seguida
```
