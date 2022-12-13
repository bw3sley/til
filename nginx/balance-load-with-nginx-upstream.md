---
title: "Balancear carga entre servidores com `upstream`"
author: "bw3sley"
slug: "balance-load-with-nginx-upstream"
tags:
  - nginx
  - proxy
  - balanceamento
created_at: "2022-12-13"

---

# Balancear carga entre servidores com `upstream`

O bloco `upstream` agrupa vários servidores de aplicação sob um mesmo nome. O Nginx distribui as requisições entre eles, e o `proxy_pass` aponta para o grupo.

```nginx
upstream api_servers {
    # padrão: round-robin (um de cada vez, em sequência)
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
    server 127.0.0.1:3003 weight=2; # recebe o dobro das requisições
    server 127.0.0.1:3004 backup;   # só entra se os outros falharem
}

server {
    listen 80;
    server_name example.com;

    location / {
        proxy_pass http://api_servers;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Como as requisições são distribuídas:

1. A 1ª vai para `3001`, a 2ª para `3002` e as seguintes seguem a ordem.
2. O servidor com `weight=2` aparece com o dobro da frequência.
3. O `backup` fica parado até os demais falharem.

Outra estratégia é enviar a requisição ao servidor com menos conexões ativas:

```nginx
upstream api_servers {
    least_conn;
    server 127.0.0.1:3001;
    server 127.0.0.1:3002;
}
```

Para testar, suba duas instâncias da aplicação em portas diferentes e faça várias chamadas com `curl http://example.com/`: a resposta deve alternar entre elas.
