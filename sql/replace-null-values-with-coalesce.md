---
title: "Substituir valores nulos com COALESCE"
author: "bw3sley"
slug: "replace-null-values-with-coalesce"
tags:
  - sql
  - null
created_at: "2022-12-26"

---

# Substituir valores nulos com COALESCE

`COALESCE` retorna o primeiro argumento que não é `NULL`, o que serve para definir valores padrão em consultas.

```sql
CREATE TABLE users (id INTEGER PRIMARY KEY, name TEXT, nickname TEXT);

INSERT INTO users VALUES (1, 'Ana', 'anita'), (2, 'Bruno', NULL), (3, 'Carla', '');

SELECT name, COALESCE(nickname, name) AS display_name
FROM users;
-- Ana    anita
-- Bruno  Bruno
-- Carla  (vazio)
```

Uma string vazia não é `NULL`, então Carla continua sem apelido visível. Combinando com `NULLIF`, que transforma o valor vazio em `NULL`, o problema some:

```sql
SELECT name, COALESCE(NULLIF(nickname, ''), name) AS display_name
FROM users;
-- Ana    anita
-- Bruno  Bruno
-- Carla  Carla
```
