---
title: "Ler e alterar conteúdo com html(), text() e val()"
author: "bw3sley"
slug: "read-and-write-content-with-html-text-and-val"
tags:
  - jquery
  - dom
created_at: "2023-09-14"

---

# Ler e alterar conteúdo com html(), text() e val()

Os três métodos servem para leitura e escrita, mas cada um trabalha com um tipo de conteúdo.

```html
<div id="box"><p>Texto <b>forte</b></p></div>
<input id="name" value="Ana">
```

```js
$("#box").html();   // "<p>Texto <b>forte</b></p>" (HTML interno)
$("#box").text();   // "Texto forte" (só o texto)
$("#name").val();   // "Ana" (valor do campo)
```

Na escrita, a diferença aparece:

```js
$("#box").html("<em>oi</em>");
// o <em> é criado como elemento

$("#box").text("<em>oi</em>");
// $("#box").html() agora é "&lt;em&gt;oi&lt;/em&gt;" (aparece como texto)

$("#name").val("Bruno").val(); // "Bruno"
```

Para exibir dados que vêm de usuários, use `.text()`. Usar `.html()` com esse conteúdo abre espaço para XSS.

Em um conjunto com vários elementos, os getters leem só do primeiro, enquanto os setters alteram todos. Os equivalentes puros são `innerHTML`, `textContent` e `value`.
