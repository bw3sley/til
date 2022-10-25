---
title: "Controlar a prévia de links compartilhados com Open Graph"
author: "bw3sley"
slug: "preview-shared-links-with-open-graph-tags"
tags:
  - seo
  - html
  - open-graph
created_at: "2022-10-24"

---

# Controlar a prévia de links compartilhados com Open Graph

As tags Open Graph dizem a redes sociais e aplicativos de mensagem **qual título, descrição e imagem mostrar** quando alguém compartilha o link da página.

```html
<head>
  <meta charset="utf-8" />
  <title>Como fazer cache no Nginx</title>

  <meta property="og:type" content="article" />
  <meta property="og:title" content="Como fazer cache no Nginx" />
  <meta
    property="og:description"
    content="Configure o expires para o navegador reaproveitar arquivos estáticos."
  />
  <meta property="og:url" content="https://example.com/nginx-cache" />
  <meta property="og:image" content="https://example.com/images/nginx-cache.png" />
  <meta property="og:image:alt" content="Diagrama de cache no Nginx" />
</head>
```

- **`og:title`** e **`og:description`**: texto da prévia.
- **`og:image`**: use um endereço completo (com `https://`); imagens em formato paisagem costumam funcionar melhor.
- **`og:url`**: o endereço principal da página.

As redes sociais guardam a prévia em cache, então depois de alterar as tags pode ser preciso usar a ferramenta de depuração da própria rede para atualizar.

As tags Open Graph afetam a prévia nas redes sociais, não o ranking no Google.
