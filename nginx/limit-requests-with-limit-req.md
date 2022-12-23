---
title: "Limitar requisições com limit_req"
author: "bw3sley"
slug: "limit-requests-with-limit-req"
tags:
  - nginx
  - security
created_at: "2022-12-23"

---

# Limitar requisições com limit_req

`limit_req` limita quantas requisições um cliente pode fazer por tempo, o que ajuda contra abuso e força bruta.

```nginx
http {
    # 10 MB de memória, 5 requisições por segundo por IP
    limit_req_zone $binary_remote_addr zone=api:10m rate=5r/s;

    server {
        location /api/ {
            limit_req zone=api burst=10 nodelay;
            limit_req_status 429;

            proxy_pass http://backend;
        }
    }
}
```

- `zone` define a área de memória e a taxa.
- `burst=10` aceita um pico de 10 requisições acima da taxa.
- `nodelay` atende o pico na hora, sem enfileirar.
- `limit_req_status 429` responde com `Too Many Requests` (o padrão é 503).

Teste com `nginx -t` antes de recarregar. Não executado aqui.
