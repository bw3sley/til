---
title: "Esperar um serviço ficar saudável com `healthcheck` e `depends_on`"
author: "bw3sley"
slug: "wait-for-healthy-service-with-depends-on"
tags:
  - docker
  - compose
  - healthcheck
created_at: "2022-12-15"

---

# Esperar um serviço ficar saudável com `healthcheck` e `depends_on`

Por padrão, o `depends_on` apenas inicia os contêineres na ordem, sem esperar o serviço estar pronto. Com um `healthcheck` e `condition: service_healthy`, a API só sobe quando o banco realmente aceita conexões.

```yaml
services:
  db:
    image: postgres:14
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: secret
      POSTGRES_DB: app
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 5

  api:
    build: .
    ports:
      - "3333:3333"
    environment:
      DATABASE_URL: postgresql://app:secret@db:5432/app
    depends_on:
      db:
        condition: service_healthy
```

- **`test`:** o comando que verifica a saúde; `pg_isready` confirma que o PostgreSQL está aceitando conexões.
- **`interval`, `timeout` e `retries`:** a cada 5 segundos, com limite de 3 segundos por tentativa, e 5 falhas seguidas marcam o serviço como não saudável.
- **`condition: service_healthy`:** a `api` só inicia depois que o `db` passar no teste.

Para acompanhar o estado:

```bash
docker compose up -d
docker compose ps
# a coluna STATUS mostra "(healthy)" quando o teste passa
```

Sem isso, a API pode tentar conectar antes de o banco terminar de inicializar e falhar na primeira execução.
