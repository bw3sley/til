---
title: "Animar com `requestAnimationFrame`"
author: "bw3sley"
slug: "run-animations-with-requestanimationframe"
tags:
  - javascript
  - animation
  - browser
created_at: "2023-12-29"

---

# Animar com `requestAnimationFrame`

`requestAnimationFrame` pede ao navegador para executar uma função **antes do próximo desenho da tela**. É a base de animações suaves em JavaScript.

## O contador de pedidos animado

```js
const el = document.querySelector("#total");
const destino = 1250;
const duracao = 1000; // ms
let inicio;

function passo(agora) {
  inicio ??= agora;
  const progresso = Math.min((agora - inicio) / duracao, 1);

  el.textContent = Math.round(destino * progresso);

  if (progresso < 1) {
    requestAnimationFrame(passo);
  }
}

requestAnimationFrame(passo);
```

- O navegador passa à função o horário atual em milissegundos (`agora`).
- A animação calcula o progresso pelo **tempo decorrido**, e não por quantidade de quadros. Assim ela dura 1 segundo tanto numa tela de 60 Hz quanto numa de 144 Hz.
- Para continuar, a função chama `requestAnimationFrame` de novo.

## Cancelar

```js
const id = requestAnimationFrame(passo);

cancelAnimationFrame(id);
```

O `requestAnimationFrame` devolve um identificador, que o `cancelAnimationFrame` usa para parar a animação.

## Por que não `setInterval`?

```js
setInterval(() => {
  el.textContent = Number(el.textContent) + 1;
}, 16);
```

O `setInterval` não sabe quando o navegador vai desenhar: pode rodar mais de uma vez por quadro ou perder quadros, e continua rodando em abas ocultas. O `requestAnimationFrame` acompanha a tela e é pausado em abas ocultas.

## Quando usar

- Animações de elementos que o CSS não consegue expressar (contadores, canvas, jogos).
- Para movimentos simples, prefira transições e animações em CSS, que o navegador otimiza melhor.

Este exemplo não foi executado, porque depende do navegador (não há `requestAnimationFrame` no Node).
