---
title: "Compartilhar lógica entre componentes com hooks personalizados"
author: "bw3sley"
slug: "share-logic-with-custom-hooks"
tags:
  - react
  - hooks
  - components
created_at: "2024-06-06"

---

# Compartilhar lógica entre componentes com hooks personalizados

Um *custom hook* é uma função que começa com `use` e usa outros hooks por dentro. Serve para tirar do componente a lógica de estado e deixar nele só a tela.

## Antes: lógica misturada no componente

```jsx
function ListaPedidos({ pedidos }) {
  const [status, setStatus] = useState("todos");
  const [busca, setBusca] = useState("");

  const visiveis = pedidos.filter(
    (p) =>
      (status === "todos" || p.status === status) &&
      p.cliente.toLowerCase().includes(busca.toLowerCase())
  );
  const total = visiveis.reduce((soma, p) => soma + p.total, 0);

  // ...JSX
}
```

Se outra tela precisar do mesmo filtro, a lógica seria copiada.

## Extrair para um hook

```jsx
function useFiltroPedidos(pedidos) {
  const [status, setStatus] = useState("todos");
  const [busca, setBusca] = useState("");

  const visiveis = useMemo(
    () =>
      pedidos.filter(
        (p) =>
          (status === "todos" || p.status === status) &&
          p.cliente.toLowerCase().includes(busca.toLowerCase())
      ),
    [pedidos, status, busca]
  );

  const total = visiveis.reduce((soma, p) => soma + p.total, 0);

  return { status, setStatus, busca, setBusca, visiveis, total };
}
```

O componente passa a ter só a tela:

```jsx
function ListaPedidos({ pedidos }) {
  const { visiveis, total, setStatus, setBusca } = useFiltroPedidos(pedidos);
  // ...JSX usando visiveis e total
}
```

Com os pedidos `Ana (pago, 120)`, `Bruno (pendente, 80)` e `Carla (pago, 300)`:

```text
sem filtro        → Ana, Bruno, Carla | 500
setStatus("pago") → Ana, Carla        | 420
setBusca("car")   → Carla             | 300
```

## Cada chamada tem seu próprio estado

Dois componentes que chamam `useFiltroPedidos` **não** compartilham o estado. O hook compartilha a **lógica**, não os valores. Para compartilhar valores, use contexto ou suba o estado para o componente pai.

## Outro exemplo: valor com atraso (debounce)

```jsx
function useDebouncedValue(valor, ms) {
  const [v, setV] = useState(valor);

  useEffect(() => {
    const timer = setTimeout(() => setV(valor), ms);
    return () => clearTimeout(timer);   // cancela se o valor mudar antes
  }, [valor, ms]);

  return v;
}
```

Com `useDebouncedValue(busca, 300)`, uma busca só roda depois de 300 ms sem digitar. No teste (30 ms), logo após mudar de `"a"` para `"ab"` o valor lido ainda era `"a"`, e `"ab"` apareceu depois da espera.

## Regras

- O nome **precisa** começar com `use`. É assim que o React e o linter sabem que as regras dos hooks se aplicam.
- Só chame hooks no topo da função, nunca dentro de `if`, `for` ou funções aninhadas.
- Um hook que não usa nenhum outro hook é só uma função comum. Não precisa de `use`.

Executado com React 19.3 e `react-dom` em jsdom (renderização real dos componentes de teste).
