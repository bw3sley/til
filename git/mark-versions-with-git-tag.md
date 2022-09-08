---
title: "Marcar versões com git tag"
author: "bw3sley"
slug: "mark-versions-with-git-tag"
tags:
  - git
  - tag
created_at: "2022-09-08"

---

# Marcar versões com git tag

Uma tag dá um nome fixo a um commit, normalmente uma versão lançada.

```bash
git tag -a v1.0.0 -m "Primeira versão"   # tag anotada (guarda autor, data e mensagem)
git tag v1.0.1-light                     # tag leve (só um nome)

git tag                                  # lista as tags
git show v1.0.0                          # mostra a tag e o commit
git tag -d v1.0.1-light                  # remove localmente
```

As tags **não** vão no `git push` comum:

```bash
git push origin v1.0.0     # envia uma tag
git push origin --tags     # envia todas
```

Para marcar um commit antigo, informe o hash no final: `git tag -a v0.9.0 abc1234 -m "Versão beta"`. Use tags anotadas para versões, pois guardam quem e quando criou.
