---
title: "Evitar palavras sozinhas na última linha com `text-wrap: pretty`"
author: "bw3sley"
slug: "avoid-orphan-words-with-text-wrap-pretty"
tags:
  - css
  - tipografia
  - text-wrap
created_at: "2024-11-20"

---

# Evitar palavras sozinhas na última linha com `text-wrap: pretty`

A última linha de um parágrafo às vezes fica com uma única palavra, a "viúva". O `text-wrap: pretty` pede ao navegador para quebrar as linhas de modo a evitar isso.

## Exemplo

```css
p {
  text-wrap: pretty;
}
```

Parágrafo sem a propriedade:

```text
Seu pedido foi enviado e deve chegar nos
próximos dias úteis, conforme o prazo
combinado com a
transportadora.
```

Com ela, o navegador pode mover uma palavra a mais para a última linha:

```text
Seu pedido foi enviado e deve chegar nos
próximos dias úteis, conforme o prazo
combinado com a transportadora.
```

O resultado exato depende da largura e da fonte, e quem decide é o navegador.

## Diferença para `balance`

| Valor | Para que serve |
|---|---|
| `balance` | deixa todas as linhas com larguras parecidas (bom para títulos) |
| `pretty` | evita a última linha curta, mantendo o resto normal (bom para parágrafos) |

```css
h1, h2 { text-wrap: balance; }
p      { text-wrap: pretty; }
```

## Cuidados

- É uma dica de qualidade: o navegador pode ignorar, e pode custar um pouco de processamento, por isso o `balance` só vale para textos curtos, e o `pretty` é pensado para parágrafos.
- Não muda o texto nem a semântica, só as quebras.

## Suporte

Segundo o `@mdn/browser-compat-data`: Chrome 130 e Safari 26. O Firefox ainda não oferece. Em navegador sem suporte, a propriedade é ignorada e nada quebra.

Não executado: o efeito é visual e depende do navegador. Os exemplos de texto acima ilustram a ideia e não são uma captura real.
