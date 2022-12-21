---
title: "Encontrar o commit que quebrou algo com git bisect"
author: "bw3sley"
slug: "find-the-bad-commit-with-git-bisect"
tags:
  - git
  - debug
created_at: "2022-12-21"

---

# Encontrar o commit que quebrou algo com git bisect

`git bisect` faz uma busca binária no histórico para achar o primeiro commit em que um problema apareceu. Informe um commit ruim e um commit bom, e o Git vai pedindo testes nos commits do meio.

```bash
git bisect start HEAD HEAD~5   # ruim = HEAD, bom = HEAD~5
```

Se houver um comando que falha quando o bug existe, o `run` automatiza tudo:

```bash
git bisect run node test.js
# df1ee6e is the first 'bad' commit
# refactor: simplify total
```

Sem script, marque cada commit manualmente:

```bash
git bisect good
git bisect bad
```

Ao final, volte para o estado original:

```bash
git bisect reset
```

Com 6 commits a busca testa poucos deles; em um histórico com mil commits bastam cerca de 10 testes.
