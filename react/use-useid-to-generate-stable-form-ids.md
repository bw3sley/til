---
title: "Usar `useId` para gerar ids estáveis em formulários"
author: "bw3sley"
slug: "use-useid-to-generate-stable-form-ids"
tags:
  - react
  - hooks
  - acessibilidade
created_at: "2022-04-04"

---

# Usar `useId` para gerar ids estáveis em formulários

`useId` gera um id único que é **igual no servidor e no cliente**. Isso evita o erro de hidratação que acontece com `Math.random()` e permite repetir o mesmo componente várias vezes sem ids duplicados.

```tsx
import { useId } from "react";

type TextFieldProps = {
  label: string;
  type?: string;
};

function TextField({ label, type = "text" }: TextFieldProps) {
  const id = useId();

  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input id={id} type={type} />
    </div>
  );
}

export function SignUpForm() {
  return (
    <form>
      <TextField label="Nome" />
      <TextField label="E-mail" type="email" />
      <TextField label="Senha" type="password" />
    </form>
  );
}
```

Cada `TextField` recebe seu próprio id, então clicar em cada `label` foca o `input` correto. Para vários ids no mesmo componente, use um único `useId` com sufixo: `` `${id}-email` ``.

Não use `useId` para a `key` de uma lista.
