---
title: "Priorizar a imagem principal com `fetchpriority`"
author: "bw3sley"
slug: "prioritize-images-with-fetchpriority"
tags:
  - html
  - performance
  - images
created_at: "2024-06-28"

---

# Priorizar a imagem principal com `fetchpriority`

O navegador decide sozinho a ordem de download dos recursos. A imagem principal da página (o banner ou a foto do produto) costuma ser o maior elemento visível, mas pode ser descoberta tarde. O atributo `fetchpriority` dá uma dica: "baixe esta primeiro".

## Uso

```html
<img
  src="/produtos/tenis-azul.jpg"
  alt="Tênis azul de corrida"
  width="800"
  height="600"
  fetchpriority="high"
/>
```

Valores:

- `high`: prioridade alta em relação a outros recursos do mesmo tipo.
- `low`: prioridade baixa.
- `auto`: o navegador decide (o padrão).

## Quando usar `high`

Em **uma** imagem: a que aparece na primeira tela e define o LCP (*Largest Contentful Paint*, a métrica de quando o maior elemento aparece). Banner de topo, foto do produto na página do produto.

## Quando usar `low`

Em imagens que aparecem na primeira tela, mas importam menos, como as miniaturas de um carrossel fora da área visível:

```html
<img src="/banners/promo-2.jpg" alt="Promoção de inverno" fetchpriority="low" />
```

## Combine com carregamento preguiçoso

Para as imagens abaixo da dobra, o ideal é `loading="lazy"`. **Nunca** coloque `lazy` na imagem principal:

```html
<!-- imagem principal: carrega já, com prioridade alta -->
<img src="/hero.jpg" alt="Coleção de outono" fetchpriority="high" />

<!-- imagens abaixo da dobra -->
<img src="/produto-2.jpg" alt="Bolsa de couro" loading="lazy" />
```

## Em `<link rel="preload">`

Quando a imagem é carregada por CSS (`background-image`), o navegador só a descobre depois de ler o CSS. Faça um *preload* e marque a prioridade:

```html
<link rel="preload" as="image" href="/hero.jpg" fetchpriority="high" />
```

## Também em JavaScript

```js
const img = new Image();
img.fetchPriority = "high";   // note o P maiúsculo na propriedade
img.src = "/hero.jpg";
```

## Cuidados

- É uma **dica**, não uma ordem: o navegador pode ignorá-la.
- Se tudo for `high`, nada é prioridade. Use em poucos recursos.
- Compatibilidade: Chrome 101, Safari 17.2 e Firefox 132. Onde não é suportado, o atributo é ignorado.
- Meça antes e depois (Lighthouse ou o painel Rede do navegador). O ganho depende da página.

Os exemplos não foram executados em navegador. A compatibilidade vem do `browser-compat-data`.
