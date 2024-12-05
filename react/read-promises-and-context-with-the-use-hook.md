---
title: "Ler promessas e contexto com o hook `use()` do React 19"
author: "bw3sley"
slug: "read-promises-and-context-with-the-use-hook"
tags:
  - react
  - hooks
  - react-19
created_at: "2024-12-05"

---

# Ler promessas e contexto com o hook `use()` do React 19

O `use()` é uma API do React 19 que lê o valor de uma **promessa** ou de um **contexto** direto no componente. Com uma promessa, o componente "suspende" até ela resolver, e o `Suspense` mostra o fallback.

## Lendo uma promessa

```jsx
import { use, Suspense } from "react";

function Pedido({ promessa }) {
  const pedido = use(promessa);        // suspende até resolver
  return <p>{pedido.cliente}</p>;
}

function Pagina({ promessa }) {
  return (
    <Suspense fallback={<p>carregando</p>}>
      <Pedido promessa={promessa} />
    </Suspense>
  );
}
```

Fluxo: primeiro aparece `carregando`; quando a promessa resolve com `{ id: 7, cliente: "Ana" }`, aparece `Ana`.

## Lendo um contexto, até dentro de um `if`

Diferente do `useContext`, o `use` pode ser chamado de forma condicional:

```jsx
function Tema({ mostrar }) {
  if (!mostrar) return null;
  const tema = use(TemaContext);   // permitido depois de um return antecipado
  return <b>{tema}</b>;
}
```

## Regra importante: a promessa precisa ser estável

Não crie a promessa dentro do componente que a lê, porque ela seria recriada a cada renderização:

```jsx
// ruim
const pedido = use(buscarPedido(id));
```

Crie-a fora, no componente pai, em um framework ou em um cache, e passe como propriedade, como no primeiro exemplo.

## Erros

Se a promessa for rejeitada, o erro sobe até o `ErrorBoundary` mais próximo. Não use `try/catch` em volta do `use`.

## Teste

Executado com React 19 e jsdom: o fallback inicial, o valor depois de resolver e a leitura de contexto dentro de um `if`. O `ErrorBoundary` e o uso com um framework de dados não foram executados.
