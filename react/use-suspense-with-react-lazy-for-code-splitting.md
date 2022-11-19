---
title: "Carregar um componente sob demanda com `React.lazy` e `Suspense`"
author: "bw3sley"
slug: "use-suspense-with-react-lazy-for-code-splitting"
tags:
  - react
  - suspense
  - performance
created_at: "2022-11-18"

---

# Carregar um componente sob demanda com `React.lazy` e `Suspense`

`lazy` adia o download de um componente até o momento em que ele é renderizado, e o `Suspense` define o que mostrar enquanto o código carrega. Isso reduz o tamanho do primeiro bundle.

```tsx
import { lazy, Suspense, useState } from "react";

// o arquivo só é baixado quando <Chart /> aparece pela primeira vez
const Chart = lazy(() => import("./Chart"));

export function Dashboard() {
  const [showChart, setShowChart] = useState(false);

  return (
    <div>
      <button onClick={() => setShowChart(true)}>Mostrar gráfico</button>

      {showChart && (
        <Suspense fallback={<p>Carregando gráfico...</p>}>
          <Chart />
        </Suspense>
      )}
    </div>
  );
}
```

```tsx
// Chart.tsx precisa exportar o componente com export default
export default function Chart() {
  return <div>Gráfico de vendas</div>;
}
```

Enquanto o arquivo `Chart` é baixado, aparece o `fallback`. Depois do primeiro carregamento, o componente fica em cache.
