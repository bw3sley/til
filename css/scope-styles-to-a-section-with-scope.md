---
title: "Limitar estilos a um trecho da página com `@scope`"
author: "bw3sley"
slug: "scope-styles-to-a-section-with-scope"
tags:
  - css
  - architecture
  - selectors
created_at: "2024-10-10"

---

# Limitar estilos a um trecho da página com `@scope`

A regra `@scope` define uma **raiz** e, se quiser, um **limite**. Os seletores dentro dela só alcançam elementos entre os dois. Dá para usar um `img` simples sem que ele vaze para a página inteira, e sem escrever nomes de classe longos.

## Exemplo: estilos de um cartão

```css
@scope (.cartao-de-pedido) {
  :scope {
    border: 1px solid #ddd;
    padding: 1rem;
  }

  h3 { margin: 0; }
  img { width: 48px; }
}
```

- `:scope` é a própria raiz (`.cartao-de-pedido`).
- `h3` e `img` valem **só** dentro de um `.cartao-de-pedido`.

## Limite: o escopo "rosquinha"

O `to (...)` exclui uma parte de dentro do escopo:

```css
@scope (.artigo-corpo) to (figure) {
  img {
    border: 5px solid black;
  }
}
```

As imagens do `.artigo-corpo` recebem a borda, **exceto** as que estão dentro de uma `<figure>`. Isso resolve o caso de um componente dentro de outro.

## Diferença para um seletor descendente

`.cartao img` também limita, mas não tem o limite inferior. Quando o `@scope` tem prioridade igual, vence o **escopo mais próximo** da raiz. Isso ajuda em componentes aninhados (um tema claro dentro de um escuro).

## Cuidados

- Dentro do `@scope`, o `:scope` conta na especificidade como uma pseudo-classe. Confira isso ao misturar com regras fora do escopo.
- Uma folha de estilos com `@scope` em um navegador sem suporte é ignorada por inteiro. Para estilos críticos, ofereça um plano B.
- É diferente do Shadow DOM: o `@scope` só organiza o CSS, e o HTML continua visível pelo restante da página.

## Suporte

Segundo o `@mdn/browser-compat-data`: Chrome 118, Firefox 146 e Safari 26.4. Nas versões 26.0 a 26.3 do Safari, as regras de `@scope` não valiam para `<input>` e `<textarea>`.

Não executado: depende de um navegador. Os trechos seguem a documentação do MDN.
