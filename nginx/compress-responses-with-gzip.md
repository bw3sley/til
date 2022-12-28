---
title: "Comprimir respostas com gzip"
author: "bw3sley"
slug: "compress-responses-with-gzip"
tags:
  - nginx
  - performance
created_at: "2022-12-28"

---

# Comprimir respostas com gzip

Comprimir textos, como HTML, CSS, JS e JSON, reduz o que é enviado pela rede.

```nginx
http {
    gzip on;
    gzip_comp_level 5;
    gzip_min_length 1024;
    gzip_vary on;
    gzip_types text/css application/javascript application/json image/svg+xml;
}
```

- `gzip_types` lista os tipos além do `text/html`, que já é comprimido.
- `gzip_min_length` evita comprimir respostas pequenas.
- `gzip_comp_level` vai de 1 (rápido) a 9 (menor); entre 4 e 6 equilibra bem.
- `gzip_vary on` acrescenta `Vary: Accept-Encoding`, para os caches distinguirem as versões.

Para conferir:

```bash
curl -s -H "Accept-Encoding: gzip" -D - -o /dev/null https://example.com/app.js | grep -i content-encoding
```

Imagens e vídeos já são comprimidos, então não entram na lista. Não executado aqui.
