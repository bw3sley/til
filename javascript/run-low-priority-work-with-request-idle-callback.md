---
title: "Rodar tarefas de baixa prioridade com `requestIdleCallback`"
author: "bw3sley"
slug: "run-low-priority-work-with-request-idle-callback"
tags:
  - javascript
  - performance
  - browser
created_at: "2024-12-17"

---

# Rodar tarefas de baixa prioridade com `requestIdleCallback`

O `requestIdleCallback` agenda uma função para quando o navegador estiver **ocioso**, sem atrapalhar cliques e animações. É ideal para tarefas que podem esperar, como enviar métricas.

## Exemplo

```js
function enviarMetricas() {
  navigator.sendBeacon("/metricas", JSON.stringify({ pagina: location.pathname }));
}

requestIdleCallback(enviarMetricas);
```

## Respeitando o tempo disponível

A função recebe um objeto `deadline`:

```js
function processarFila(deadline) {
  while (deadline.timeRemaining() > 0 && fila.length > 0) {
    processar(fila.shift());      // uma pequena tarefa por vez
  }
  if (fila.length > 0) {
    requestIdleCallback(processarFila);   // continua no próximo intervalo livre
  }
}

requestIdleCallback(processarFila);
```

`timeRemaining()` diz quantos milissegundos ainda restam. Quebre o trabalho em pedaços pequenos.

## Garantindo que rode

Sem opções, a função pode esperar muito se o navegador estiver sempre ocupado. Com `timeout`, ela roda no máximo depois desse tempo:

```js
requestIdleCallback(enviarMetricas, { timeout: 2000 });
```

## Cancelando

```js
const id = requestIdleCallback(enviarMetricas);
cancelIdleCallback(id);
```

## O que não fazer

- Alterar o DOM dentro do callback: use `requestAnimationFrame` para isso.
- Contar com tempo ocioso para algo que o usuário espera ver.

## Alternativa para quem não tem suporte

```js
const idle = window.requestIdleCallback ?? ((fn) => setTimeout(fn, 1));
idle(enviarMetricas);
```

O Safari só tem a API atrás de uma flag, então um `setTimeout` de reserva é necessário se ele for um público importante.

## Suporte

Segundo o `@mdn/browser-compat-data`: Chrome 47, Firefox 55 e Safari apenas como prévia, atrás de uma flag.

Não executado: depende do agendamento de um navegador. As funções `processar`, `fila` e `enviarMetricas` são fictícias.
