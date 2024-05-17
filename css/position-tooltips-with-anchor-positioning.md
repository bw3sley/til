---
title: "Posicionar tooltips ao lado de um elemento com CSS anchor positioning"
author: "bw3sley"
slug: "position-tooltips-with-anchor-positioning"
tags:
  - css
  - layout
  - anchor-positioning
created_at: "2024-05-16"

---

# Posicionar tooltips ao lado de um elemento com CSS anchor positioning

O *anchor positioning* (Chrome 125, maio de 2024) permite posicionar um elemento em relação a **outro**, só com CSS. É o caso de tooltips, menus e popovers que antes pediam cálculo em JavaScript.

## Conceitos

- **Âncora:** o elemento de referência (um botão, por exemplo). Recebe `anchor-name`.
- **Elemento ancorado:** quem se posiciona perto da âncora (o tooltip). Usa `position-anchor` e a função `anchor()`.

## Exemplo: tooltip abaixo de um botão

```html
<button class="ajuda">Frete grátis?</button>
<div class="dica">Acima de R$ 200 em todo o Brasil.</div>
```

```css
.ajuda {
  anchor-name: --ajuda;
}

.dica {
  position: absolute;
  position-anchor: --ajuda;

  top: anchor(bottom);            /* o topo da dica encosta na base do botão */
  left: anchor(left);             /* alinha pela esquerda */
  margin-top: 8px;
}
```

- `anchor-name` dá um nome (começa com `--`) à âncora.
- `position-anchor` liga o elemento ancorado a esse nome.
- `anchor(bottom)` devolve a posição da borda inferior da âncora. Só funciona nas propriedades de posição (`top`, `left`, `right`, `bottom`).

## Centralizar em relação ao botão

```css
.dica {
  position: absolute;
  position-anchor: --ajuda;
  top: anchor(bottom);
  justify-self: anchor-center;
  margin-top: 8px;
}
```

`anchor-center` centraliza o elemento ancorado na âncora.

## Tamanho igual ao da âncora

```css
.menu {
  position: absolute;
  position-anchor: --botao-menu;
  top: anchor(bottom);
  left: anchor(left);
  width: anchor-size(width);   /* mesma largura do botão */
}
```

## Várias âncoras

Cada tooltip da página precisa de um nome único. Em listas, isso pede nomes gerados:

```css
.linha:nth-child(1) .ajuda { anchor-name: --a1; }
.linha:nth-child(2) .ajuda { anchor-name: --a2; }
```

Em um projeto real, o nome costuma ser definido por `style="anchor-name: --a1"` no HTML.

## E se a dica não couber na tela?

O CSS tem as opções de reposicionamento (`position-try-fallbacks`) para virar a dica para cima quando não há espaço embaixo. Nas versões mais novas do CSS também existe `position-area`, um atalho para posicionar por regiões em volta da âncora.

## Cuidados

- Chrome 125 e Safari 26 aceitam `anchor-name`. O Firefox passou a aceitar na versão 147. Para navegadores sem suporte, a dica fica sem posição: mantenha uma alternativa com `position: absolute` simples.
- Combina bem com o atributo `popover` do HTML: o popover aparece na camada superior e o CSS o posiciona perto do botão.

Os exemplos não foram executados em navegador. A sintaxe foi conferida na documentação do MDN e a compatibilidade no `browser-compat-data`.
