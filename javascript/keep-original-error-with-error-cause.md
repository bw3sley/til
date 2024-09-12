---
title: "Manter o erro original com a opção `cause` do `Error`"
author: "bw3sley"
slug: "keep-original-error-with-error-cause"
tags:
  - javascript
  - errors
  - debugging
created_at: "2024-09-12"

---

# Manter o erro original com a opção `cause` do `Error`

Ao capturar um erro e lançar outro mais claro, é fácil perder o erro original. A opção `cause` do construtor de `Error` guarda o erro de baixo dentro do novo.

## Exemplo: erro de negócio em cima de um erro técnico

```js
async function buscarPedido(id) {
  try {
    return await consultarBanco(id);
  } catch (erro) {
    throw new Error(`Não foi possível carregar o pedido ${id}`, { cause: erro });
  }
}

try {
  await buscarPedido(42);
} catch (e) {
  console.log(e.message);        // Não foi possível carregar o pedido 42
  console.log(e.cause.message);  // o erro original do banco
}
```

A mensagem de cima serve para o usuário ou para o log de negócio. A `cause` guarda o motivo técnico, com o `stack` original.

## Encadear vários níveis

```js
const original = new Error("db");
const erro = new Error("falhou", { cause: original });
erro.cause.message; // "db"
```

A `cause` pode ser qualquer valor, mas o ideal é que seja um `Error`.

## Cuidados

- Sem a opção, o erro original só vive se você o imprimir antes de relançar. Quase sempre ele se perde.
- `console.log` do Node e o DevTools dos navegadores mostram a `cause` ao imprimir o erro. Se você enviar o erro para um serviço de logs, confirme se a `cause` é serializada: um `JSON.stringify(erro)` **não** inclui `message`, `stack` nem `cause`.
- `AggregateError` é outra coisa: reúne vários erros de uma vez.

## Suporte

Segundo o `@mdn/browser-compat-data`: Chrome 93, Firefox 91 e Safari 15.

Executado no Node 26 (a leitura de `cause`). O `JSON.stringify` do erro e o trecho com `consultarBanco` (função fictícia) não foram executados.
