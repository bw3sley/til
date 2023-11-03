---
title: "Registrar variáveis CSS tipadas com `@property`"
author: "bw3sley"
slug: "register-typed-custom-properties-with-property"
tags:
  - css
  - custom-properties
  - animation
created_at: "2023-11-03"

---

# Registrar variáveis CSS tipadas com `@property`

Uma variável CSS comum (`--cor`) é só texto para o navegador. Com `@property`, você diz o tipo dela, e ela passa a poder ser animada.

## Registrar uma variável

```css
@property --progresso {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 0%;
}
```

- `syntax` é o tipo aceito (`<color>`, `<length>`, `<number>`, `<angle>`, `<percentage>`…).
- `inherits` diz se os elementos filhos herdam o valor.
- `initial-value` é obrigatório quando o tipo não é `*`.

## O problema que isso resolve

Sem o registro, o navegador não consegue animar uma variável, porque ele não sabe o que há entre `0%` e `100%`. Ele só troca de um valor para outro de uma vez.

## Barra de progresso de pedido animada

```css
@property --progresso {
  syntax: "<percentage>";
  inherits: false;
  initial-value: 0%;
}

.barra {
  height: 12px;
  border-radius: 6px;
  background: linear-gradient(
    to right,
    seagreen var(--progresso),
    #e5e7eb var(--progresso)
  );
  transition: --progresso 600ms ease;
}

.barra.entregue {
  --progresso: 100%;
}
```

Ao adicionar a classe `entregue`, o preenchimento cresce suavemente. Um `linear-gradient` normal não anima, mas a variável tipada sim.

## Valor inválido

Com o tipo registrado, um valor que não combina é ignorado:

```css
.barra { --progresso: azul; } /* inválido para <percentage>: usa o valor inicial */
```

## Registrar pelo JavaScript

```js
CSS.registerProperty({
  name: "--progresso",
  syntax: "<percentage>",
  inherits: false,
  initialValue: "0%",
});
```

Estes exemplos não foram executados, porque dependem do navegador. Confira o suporte antes de usar em produção.
