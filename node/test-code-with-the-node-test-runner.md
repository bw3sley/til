---
title: "Testar código com o test runner nativo do Node"
author: "bw3sley"
slug: "test-code-with-the-node-test-runner"
tags:
  - node
  - testing
  - node-test
created_at: "2023-04-24"

---

# Testar código com o test runner nativo do Node

O Node tem um test runner embutido no módulo `node:test`, sem precisar instalar Jest ou Vitest para casos simples.

## Função a testar

```js
// desconto.js
function calcularTotal(itens, cupom) {
  const subtotal = itens.reduce((soma, i) => soma + i.preco * i.qtd, 0);
  return cupom === "DEZ" ? subtotal * 0.9 : subtotal;
}

module.exports = { calcularTotal };
```

## Teste

```js
// desconto.test.js
const { describe, it } = require("node:test");
const assert = require("node:assert/strict");
const { calcularTotal } = require("./desconto");

describe("calcularTotal", () => {
  const itens = [{ preco: 50, qtd: 2 }, { preco: 20, qtd: 1 }];

  it("soma os itens sem cupom", () => {
    assert.equal(calcularTotal(itens), 120);
  });

  it("aplica 10% com o cupom DEZ", () => {
    assert.equal(calcularTotal(itens, "DEZ"), 108);
  });
});
```

`describe` e `it` agrupam e nomeiam os testes. O `assert/strict` compara com `===`, sem as conversões do `==`.

## Rodar

```bash
node --test
```

Sem argumentos, o Node procura arquivos como `*.test.js`. Você também pode passar uma pasta: `node --test pasta/`.

## Quando um teste falha

```text
✔ soma os itens sem cupom
✔ aplica 10% com o cupom DEZ
✖ falha de propósito

AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:
108 !== 100
```

A saída mostra o valor recebido e o esperado, e o processo termina com código de erro (útil no CI).

## Pular e marcar pendentes

```js
it("ainda não implementado", { todo: true }, () => {});
it("desativado", { skip: "motivo aqui" }, () => {});
```

Exemplos executados no Node. O test runner passou a ser estável no Node 20.
