---
title: "Encaminhar requisições para uma aplicação com `proxy_pass`"
author: "bw3sley"
slug: "forward-requests-with-proxy-pass"
tags:
  - nginx
  - proxy
  - node
created_at: "2022-12-12"

---

# Encaminhar requisições para uma aplicação com `proxy_pass`

Com `proxy_pass`, o Nginx recebe a requisição e a **repassa para outra aplicação**, como um servidor Node.js. Esse é o modelo de proxy reverso: o Nginx fica na frente e a aplicação fica atrás.

```nginx
server {
    listen 80;
    server_name example.com;

    location /api/ {
        proxy_pass http://127.0.0.1:3333/;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

Com a barra final em `proxy_pass http://127.0.0.1:3333/;`, o Nginx **remove** o prefixo `/api/` ao repassar:

| Requisição recebida | Enviada à aplicação |
|---|---|
| `GET /api/orders` | `GET /orders` |
| `GET /api/users/10` | `GET /users/10` |

Sem a barra final, o caminho seria repassado inteiro (`/api/orders`).

- **`Host`:** mantém o domínio original da requisição.
- **`X-Real-IP` e `X-Forwarded-For`:** informam o IP real da pessoa, pois a aplicação só enxerga o Nginx.
- **`X-Forwarded-Proto`:** indica se a requisição original usou `http` ou `https`.

Depois de alterar, valide e recarregue:

```bash
sudo nginx -t && sudo systemctl reload nginx
```
