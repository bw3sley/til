---
title: "Remover eventos com off() e namespaces"
author: "bw3sley"
slug: "remove-handlers-with-off-and-namespaces"
tags:
  - jquery
  - events
created_at: "2023-11-02"

---

# Remover eventos com off() e namespaces

Um namespace é um sufixo no nome do evento, como `click.audit`. Ele permite remover um grupo de handlers sem afetar os demais.

```js
const log = [];

$("#btn")
  .on("click.audit", () => log.push("audit"))
  .on("click.ui", () => log.push("ui"));

$("#btn").off(".audit");   // remove só os handlers do namespace audit

$("#btn").trigger("click");
log; // ["ui"]
```

Formas de remover:

```js
$("#btn").off("click");          // todos os handlers de click
$("#btn").off("click", handler); // um handler específico
$("#btn").off();                 // todos os eventos do elemento
```

Isso é útil em componentes que precisam limpar só o que registraram, sem tirar eventos de outros scripts.
