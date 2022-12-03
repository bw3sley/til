---
title: "Modelar variantes com uniões discriminadas"
author: "bw3sley"
slug: "model-variants-with-discriminated-unions"
tags:
  - typescript
  - types
created_at: "2022-12-02"

---

# Modelar variantes com uniões discriminadas

Uma união discriminada combina tipos de objeto que compartilham uma propriedade literal em comum. Ao checar essa propriedade, o TypeScript descobre qual variante está em uso.

```ts
type PaymentResult =
  | { status: "approved"; transactionId: string }
  | { status: "declined"; reason: string }
  | { status: "pending"; retryAfterSeconds: number };

function describe(result: PaymentResult): string {
  switch (result.status) {
    case "approved":
      return `Aprovado: ${result.transactionId}`;
    case "declined":
      return `Recusado: ${result.reason}`;
    case "pending":
      return `Tentar de novo em ${result.retryAfterSeconds}s`;
  }
}
```

Dentro de cada `case`, apenas as propriedades daquela variante ficam disponíveis. Acessar `result.reason` no caso `approved` gera erro de compilação.

```ts
const result: PaymentResult = { status: "declined", reason: "Saldo insuficiente" };

if (result.status === "approved") {
  console.log(result.transactionId);
}
```
