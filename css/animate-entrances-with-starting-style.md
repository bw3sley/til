---
title: "Animar a entrada de elementos com `@starting-style`"
author: "bw3sley"
slug: "animate-entrances-with-starting-style"
tags:
  - css
  - animation
  - transition
created_at: "2024-06-11"

---

# Animar a entrada de elementos com `@starting-style`

Transições de CSS só acontecem entre **dois estados** de um elemento que já existe. Quando um elemento acaba de aparecer, não há estado anterior para animar. O `@starting-style` define de onde a transição de entrada deve partir.

## O problema

```css
.aviso {
  opacity: 1;
  transition: opacity 0.4s;
}
```

Se o `.aviso` for adicionado à página (ou mudar de `display: none` para visível), ele surge já com `opacity: 1`. Nenhuma transição acontece.

## A solução

```css
.aviso {
  opacity: 1;
  transform: translateY(0);
  transition: opacity 0.4s, transform 0.4s;

  @starting-style {
    opacity: 0;
    transform: translateY(-12px);
  }
}
```

No primeiro quadro, o elemento usa os valores de `@starting-style` e depois transiciona para os valores normais. O aviso entra deslizando e aparecendo.

A forma sem aninhamento também funciona:

```css
@starting-style {
  .aviso {
    opacity: 0;
  }
}
```

## Mostrar e esconder com `display`

Para elementos que alternam `display: none`, use `transition-behavior: allow-discrete`. Ele permite que o `display` entre na transição:

```css
.toast {
  display: block;
  opacity: 1;
  transition: opacity 0.3s, display 0.3s allow-discrete;

  @starting-style {
    opacity: 0;
  }
}

.toast.escondido {
  display: none;
  opacity: 0;
}
```

- Ao **entrar**, o `@starting-style` anima de `opacity: 0` até `1`.
- Ao **sair**, o `display: none` só é aplicado depois de a transição de `opacity` terminar, graças ao `allow-discrete`.

## Uso com `<dialog>` e `popover`

Esses elementos ficam na camada superior (*top layer*) e alternam entre `display: none` e visível. O mesmo padrão serve para animar a abertura de um modal ou menu:

```css
dialog {
  opacity: 1;
  transition: opacity 0.25s, display 0.25s allow-discrete, overlay 0.25s allow-discrete;
}

dialog:not([open]) {
  opacity: 0;
}

dialog[open] {
  @starting-style {
    opacity: 0;
  }
}
```

A propriedade `overlay` mantém o elemento na camada superior durante a animação de saída. Hoje só o Chrome a oferece. Nos outros navegadores, a entrada anima e a saída acontece sem animação.

## Cuidados

- `@starting-style` vale para o **primeiro** estilo do elemento. Ele não faz nada em mudanças posteriores.
- Compatibilidade: Chrome 117, Firefox 129 e Safari 17.5 (`allow-discrete` desde Chrome 117, Firefox 129 e Safari 17.4). Em navegador sem suporte, o elemento aparece sem animação, sem prejuízo.
- Respeite `prefers-reduced-motion` e desligue a animação para quem a desativou no sistema.

Os exemplos de CSS não foram executados em navegador. A compatibilidade vem do `browser-compat-data`.
