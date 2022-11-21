---
title: "Capturar erros de renderização com um Error Boundary"
author: "bw3sley"
slug: "use-error-boundary-to-catch-render-errors"
tags:
  - react
  - erros
  - componentes
created_at: "2022-11-21"

---

# Capturar erros de renderização com um Error Boundary

Um Error Boundary captura erros lançados **durante a renderização** dos componentes filhos e mostra uma interface alternativa, em vez de derrubar a tela inteira. Ele ainda precisa ser uma **classe**, pois não existe um hook equivalente.

```tsx
import { Component, ErrorInfo, ReactNode } from "react";

type ErrorBoundaryProps = {
  fallback: ReactNode;
  children: ReactNode;
};

type ErrorBoundaryState = {
  hasError: boolean;
};

export class ErrorBoundary extends Component<ErrorBoundaryProps, ErrorBoundaryState> {
  state: ErrorBoundaryState = { hasError: false };

  static getDerivedStateFromError(): ErrorBoundaryState {
    return { hasError: true };
  }

  componentDidCatch(error: Error, info: ErrorInfo) {
    console.error(error, info.componentStack);
  }

  render() {
    if (this.state.hasError) return this.props.fallback;

    return this.props.children;
  }
}
```

```tsx
function BrokenProfile({ user }: { user: { name: string } | null }) {
  return <p>{user!.name}</p>; // lança erro quando user é null
}

export function App() {
  return (
    <div>
      <h1>Meu app</h1>

      <ErrorBoundary fallback={<p>Não foi possível carregar o perfil.</p>}>
        <BrokenProfile user={null} />
      </ErrorBoundary>
    </div>
  );
}
```

O título continua na tela e apenas o perfil é substituído pela mensagem.

Um Error Boundary **não captura** erros em eventos (`onClick`), código assíncrono e renderização no servidor. Para esses casos, use `try/catch`.
