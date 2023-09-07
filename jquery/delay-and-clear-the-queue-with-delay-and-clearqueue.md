---
title: "Pausar e limpar a fila com delay() e clearQueue()"
author: "bw3sley"
slug: "delay-and-clear-the-queue-with-delay-and-clearqueue"
tags:
  - jquery
  - queue
created_at: "2023-09-07"

---

# Pausar e limpar a fila com delay() e clearQueue()

`.delay(ms)` coloca uma pausa na fila, adiando o que vem depois dela. `.clearQueue()` remove todas as funções que ainda não rodaram.

```js
$("#notice")
  .fadeIn(200)
  .delay(2000)      // espera 2 segundos
  .fadeOut(200);
```

O `delay` só funciona com itens da fila, como efeitos. Em ações comuns, como `.addClass()`, ele não tem efeito, e nesse caso a saída é usar `.queue()`:

```js
$("#notice")
  .addClass("visible")
  .delay(2000)
  .queue(function (next) {
    $(this).removeClass("visible");
    next();
  });
```

Para cancelar o que estava pendente, por exemplo ao clicar em "fechar":

```js
$("#close").on("click", function () {
  $("#notice").clearQueue().hide();
});
```

`.stop()` também interrompe a animação atual. `clearQueue` apenas limpa o que ainda não começou.
