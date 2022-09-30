---
title: "Tratar erros e executar limpeza com try, catch e finally"
author: "bw3sley"
slug: "handle-errors-with-try-catch-finally"
tags:
  - javascript
  - errors
created_at: "2022-09-30"

---

# Tratar erros e executar limpeza com try, catch e finally

`catch` recebe um erro lançado no bloco `try`. O bloco `finally` é executado antes de sair da estrutura, mesmo quando ocorre um erro.

```js
try {
  JSON.parse("{");
} catch (error) {
  console.log("JSON inválido");
} finally {
  console.log("Processamento encerrado");
}
```
