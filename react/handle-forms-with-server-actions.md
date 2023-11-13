---
title: "Tratar formulários com Server Actions no Next.js"
author: "bw3sley"
slug: "handle-forms-with-server-actions"
tags:
  - react
  - nextjs
  - server-actions
created_at: "2023-11-13"

---

# Tratar formulários com Server Actions no Next.js

Server Actions são funções que rodam no servidor e podem ser ligadas direto ao `action` de um `<form>`, sem criar uma rota de API.

## A ação

```ts
// app/pedidos/actions.ts
'use server'

import { revalidatePath } from 'next/cache'

export async function criarPedido(formData: FormData) {
  const cliente = String(formData.get('cliente'))
  const total = Number(formData.get('total'))

  if (!cliente || Number.isNaN(total) || total <= 0) {
    throw new Error('Dados inválidos')
  }

  await db.pedido.create({ data: { cliente, total } })

  revalidatePath('/pedidos')
}
```

- `'use server'` no topo do arquivo marca todas as funções exportadas como Server Actions.
- Os campos chegam em um `FormData`, lidos pelo atributo `name` de cada `input`.
- `revalidatePath` pede ao Next para refazer os dados dessa página.

## O formulário

```tsx
// app/pedidos/novo/page.tsx
import { criarPedido } from '../actions'

export default function NovoPedido() {
  return (
    <form action={criarPedido}>
      <input name="cliente" placeholder="Cliente" required />
      <input name="total" type="number" step="0.01" required />
      <button type="submit">Criar pedido</button>
    </form>
  )
}
```

Não há `onSubmit`, `fetch` nem rota `/api/pedidos`. O Next cuida do envio.

## Pontos de atenção

- **Valide no servidor.** Uma Server Action é um endpoint público. Quem quiser pode chamá-la sem passar pelo seu formulário, então nunca confie só na validação do navegador.
- **Autentique dentro da ação** quando ela mexer em dados do usuário.
- Se precisar redirecionar depois, chame `redirect()` por último, porque ele interrompe a função lançando uma exceção interna: o `revalidatePath` vem antes.
- O formulário também funciona sem JavaScript no navegador, porque é um `<form>` de verdade.

Este exemplo não foi executado, porque precisa de um projeto Next.js 14 com banco de dados. A sintaxe foi conferida na documentação oficial.
