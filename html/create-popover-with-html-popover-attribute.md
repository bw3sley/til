---
title: "Criar um popover com o atributo `popover`"
author: "bw3sley"
slug: "create-popover-with-html-popover-attribute"
tags:
  - html
  - popover
  - interface
created_at: "2023-06-14"

---

# Criar um popover com o atributo `popover`

O atributo `popover` transforma um elemento em uma camada flutuante controlada pelo próprio HTML: abrir, fechar ao clicar fora ou com `Esc`, tudo sem JavaScript. Apareceu nos navegadores a partir de maio de 2023.

```html
<button popovertarget="user-menu">Abrir menu</button>

<div id="user-menu" popover>
  <p>Olá, Ana!</p>
  <a href="/perfil">Meu perfil</a>
  <a href="/sair">Sair</a>
</div>
```

```css
#user-menu {
  padding: 12px;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  background: white;
}

/* estilo aplicado só enquanto o popover está aberto */
#user-menu:popover-open {
  box-shadow: 0 8px 24px rgb(0 0 0 / 0.15);
}

/* fundo atrás do popover (útil em avisos maiores) */
#user-menu::backdrop {
  background: rgb(0 0 0 / 0.1);
}
```

- **`popover`:** marca o elemento como popover, escondido por padrão.
- **`popovertarget="id"`:** o botão abre e fecha o popover com esse id.
- **Fechamento automático:** clicar fora ou apertar `Esc` fecha o popover (o modo padrão, `auto`).

Botões separados para abrir e fechar:

```html
<button popovertarget="notice" popovertargetaction="show">Mostrar aviso</button>

<div id="notice" popover="manual">
  <p>Seu perfil foi atualizado.</p>
  <button popovertarget="notice" popovertargetaction="hide">Fechar</button>
</div>
```

Com `popover="manual"`, o popover **não** fecha ao clicar fora: só pelo botão com `hide`. Dá para controlar também por JavaScript com `element.showPopover()` e `element.hidePopover()`.
