---
title: "Descrever produtos para o Google com JSON-LD"
author: "bw3sley"
slug: "describe-products-with-json-ld"
tags:
  - seo
  - structured-data
  - json-ld
created_at: "2023-11-10"

---

# Descrever produtos para o Google com JSON-LD

Dados estruturados dizem ao Google o que a página é (produto, receita, artigo). O formato mais usado é o JSON-LD, um bloco de JSON dentro de um `<script>`.

## Produto com preço e avaliação

```html
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "Product",
  "name": "Teclado mecânico ABNT2",
  "image": "https://loja.exemplo.com/img/teclado.jpg",
  "description": "Teclado mecânico com layout ABNT2 e switch azul.",
  "sku": "TEC-001",
  "offers": {
    "@type": "Offer",
    "price": "299.90",
    "priceCurrency": "BRL",
    "availability": "https://schema.org/InStock",
    "url": "https://loja.exemplo.com/produtos/teclado"
  },
  "aggregateRating": {
    "@type": "AggregateRating",
    "ratingValue": "4.6",
    "reviewCount": "128"
  }
}
</script>
```

- `@context` e `@type` dizem que o vocabulário é o schema.org e que o item é um `Product`.
- `offers` leva preço e moeda. Use ponto no decimal e o código da moeda (`BRL`).
- `availability` usa uma URL fixa do schema.org (`InStock`, `OutOfStock`…).

## Regras importantes

- Os dados precisam bater com o que **aparece na página**. Avaliação e preço inventados só no JSON-LD podem ser tratados como spam.
- Marcar não garante o destaque nos resultados do Google. Ele decide se mostra.
- Um erro de vírgula quebra o bloco inteiro, porque é JSON de verdade.

## Gerar com cuidado em código

No JavaScript, monte um objeto e use `JSON.stringify` para evitar erro de vírgula:

```js
const produto = {
  "@context": "https://schema.org",
  "@type": "Product",
  name: "Teclado mecânico ABNT2",
  offers: { "@type": "Offer", price: "299.90", priceCurrency: "BRL" },
};

const tag = `<script type="application/ld+json">${JSON.stringify(produto)}</script>`;
```

## Validar

Teste a URL no **Teste de Resultados Ricos** do Google e acompanhe os erros no Search Console.

O bloco JSON foi validado com `JSON.parse` no Node. A leitura pelo Google não foi testada.
