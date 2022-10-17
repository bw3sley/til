---
title: "Entender como o DNS resolve um domínio"
author: "bw3sley"
slug: "understand-how-dns-resolves-a-domain"
tags:
  - internet
  - dns
  - redes
created_at: "2022-10-17"

---

# Entender como o DNS resolve um domínio

O DNS transforma um nome como `www.example.com` no endereço IP do servidor. A resposta vem de uma cadeia de consultas, e cada etapa guarda o resultado em cache para as próximas.

Caminho de uma consulta para `www.example.com`:

1. **Cache local:** o navegador e o sistema operacional verificam se já sabem o IP.
2. **Resolvedor:** se não souberem, perguntam ao resolvedor do provedor de internet (ou a um público, como `8.8.8.8`).
3. **Servidor raiz:** o resolvedor pergunta quem cuida do `.com`.
4. **Servidor do TLD:** o servidor do `.com` indica quem cuida de `example.com`.
5. **Servidor autoritativo:** ele responde com o IP de `www.example.com`.
6. **Resposta e cache:** o resolvedor devolve o IP e o guarda pelo tempo definido no **TTL** do registro.

Para ver isso na prática:

```bash
# consulta simples
nslookup www.example.com

# mostra o IP e o TTL restante
dig www.example.com

# acompanha a cadeia: raiz, .com e servidor autoritativo
dig +trace www.example.com
```

Por isso uma mudança de IP no DNS pode demorar a aparecer: os caches só expiram quando o TTL termina.
