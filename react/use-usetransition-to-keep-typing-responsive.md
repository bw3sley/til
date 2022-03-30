---
title: "Usar `useTransition` para manter a digitação fluida"
author: "bw3sley"
slug: "use-usetransition-to-keep-typing-responsive"
tags:
  - react
  - hooks
  - performance
created_at: "2022-03-30"

---

# Usar `useTransition` para manter a digitação fluida

`useTransition` marca uma atualização de estado como **não urgente**. O React continua priorizando o que a pessoa vê imediatamente, como o texto digitado, e deixa a atualização pesada, como filtrar milhares de itens, para depois.

```tsx
import { useState, useTransition } from "react";

const products = Array.from({ length: 5000 }, (_, index) => `Produto ${index + 1}`);

export function ProductSearch() {
  const [query, setQuery] = useState("");
  const [filter, setFilter] = useState("");
  const [isPending, startTransition] = useTransition();

  function handleChange(event: React.ChangeEvent<HTMLInputElement>) {
    const value = event.target.value;

    setQuery(value); // urgente: o input responde na hora

    startTransition(() => {
      setFilter(value); // não urgente: a lista pode atualizar depois
    });
  }

  const visibleProducts = products.filter((product) =>
    product.toLowerCase().includes(filter.toLowerCase()),
  );

  return (
    <div>
      <input value={query} onChange={handleChange} placeholder="Buscar produto" />

      {isPending && <p>Atualizando lista...</p>}

      <ul>
        {visibleProducts.map((product) => (
          <li key={product}>{product}</li>
        ))}
      </ul>
    </div>
  );
}
```

`isPending` indica que a transição ainda não terminou, útil para mostrar um aviso de carregamento.
