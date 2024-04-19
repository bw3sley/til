---
title: "Definir cores para tema claro e escuro com `light-dark()`"
author: "bw3sley"
slug: "support-light-and-dark-with-light-dark"
tags:
  - css
  - color
  - dark-mode
created_at: "2024-04-18"

---

# Definir cores para tema claro e escuro com `light-dark()`

`light-dark()` recebe duas cores: a primeira vale para o tema claro e a segunda para o escuro. Dispensa a duplicação com `@media (prefers-color-scheme: dark)`.

## Antes

```css
.card {
  background: #ffffff;
  color: #1f2933;
}

@media (prefers-color-scheme: dark) {
  .card {
    background: #1f2933;
    color: #f5f7fa;
  }
}
```

## Com `light-dark()`

```css
:root {
  color-scheme: light dark;
}

.card {
  background: light-dark(#ffffff, #1f2933);
  color: light-dark(#1f2933, #f5f7fa);
}
```

A função escolhe a cor conforme o esquema de cores ativo na página.

## É preciso declarar `color-scheme`

O `light-dark()` só funciona se a página declarar que aceita os dois temas:

```css
:root {
  color-scheme: light dark;
}
```

Sem essa linha, o esquema é só `light` e a função sempre devolve a primeira cor.

## Forçar um tema em uma parte da página

Como depende do `color-scheme`, dá para mudar o tema de um trecho só:

```css
.painel-escuro {
  color-scheme: dark;
}
```

Dentro de `.painel-escuro`, todas as chamadas de `light-dark()` devolvem a segunda cor, mesmo que o sistema esteja no tema claro.

## Com variáveis

```css
:root {
  color-scheme: light dark;
  --fundo: light-dark(#ffffff, #1f2933);
  --texto: light-dark(#1f2933, #f5f7fa);
  --destaque: light-dark(#0b6bcb, #6cb2ff);
}
```

## Cuidados

- A função só aceita **cores**. Para trocar uma imagem ou um tamanho por tema, continue usando `@media (prefers-color-scheme)`.
- Está disponível nos navegadores modernos desde março de 2024 (Chrome 123, Firefox 120 e Safari 17.5). Em navegadores mais antigos, a declaração é ignorada: deixe uma cor comum antes como alternativa.

```css
.card {
  background: #ffffff;                        /* alternativa */
  background: light-dark(#ffffff, #1f2933);
}
```

Os exemplos de CSS não foram executados em navegador. A compatibilidade vem do MDN e do browser-compat-data.
