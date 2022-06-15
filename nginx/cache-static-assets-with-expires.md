---
title: "Fazer cache de arquivos estáticos com `expires` no Nginx"
author: "bw3sley"
slug: "cache-static-assets-with-expires"
tags:
  - nginx
  - cache
  - performance
created_at: "2022-06-15"

---

# Fazer cache de arquivos estáticos com `expires` no Nginx

A diretiva `expires` envia cabeçalhos de cache ao navegador, que passa a **reutilizar** CSS, JavaScript e imagens em vez de baixá-los a cada visita.

```nginx
server {
    listen 80;
    server_name example.com;
    root /var/www/site;

    # arquivos estáticos: o navegador guarda por 30 dias
    location ~* \.(css|js|png|jpg|jpeg|svg|woff2)$ {
        expires 30d;
    }

    # HTML: não guarda, para sempre buscar a versão nova
    location / {
        expires -1;
        try_files $uri $uri/ /index.html;
    }
}
```

Depois de recarregar o Nginx, confira os cabeçalhos com `curl`:

```bash
sudo nginx -t && sudo systemctl reload nginx

curl -I http://example.com/styles.css
# Expires: ...
# Cache-Control: max-age=2592000
```

- `expires 30d;` envia `Cache-Control: max-age=2592000` (30 dias em segundos).
- `expires -1;` envia `Cache-Control: no-cache`.

Com cache longo, troque o nome do arquivo quando ele mudar (como `styles.v2.css`), senão o navegador continua usando a versão antiga.
