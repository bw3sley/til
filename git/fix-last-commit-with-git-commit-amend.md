---
title: "Corrigir o último commit com git commit --amend"
author: "bw3sley"
slug: "fix-last-commit-with-git-commit-amend"
tags:
  - git
  - commit
created_at: "2022-11-30"

---

# Corrigir o último commit com git commit --amend

`git commit --amend` substitui o último commit por um novo, útil para corrigir a mensagem ou incluir um arquivo esquecido.

Corrigindo somente a mensagem:

```bash
git commit -m "feat: ad note"
git commit --amend -m "feat: add note"
```

Incluindo mais alterações no mesmo commit, mantendo a mensagem:

```bash
echo "y" >> n.txt
git add n.txt
git commit --amend --no-edit
```

O commit antigo é trocado por outro com hash diferente. Por isso, use `--amend` apenas em commits que ainda não foram enviados. Se o commit já estiver no remoto, será preciso forçar o push e isso reescreve o histórico de quem já o baixou.
