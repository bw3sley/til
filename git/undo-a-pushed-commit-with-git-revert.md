---
title: "Desfazer um commit já enviado com `git revert`"
author: "bw3sley"
slug: "undo-a-pushed-commit-with-git-revert"
tags:
  - git
  - history
  - undo

created_at: "2023-02-21"

---

# Desfazer um commit já enviado com `git revert`

`git reset` reescreve o histórico, o que atrapalha quem já baixou o commit. `git revert` cria um commit novo que desfaz o anterior e é seguro em branch compartilhada.

## Histórico de exemplo

```bash
git log --oneline
# c0be168 tres
# 0e74791 dois
# d9a58b3 um
```

## Reverter o último commit

```bash
git revert --no-edit HEAD
```

```bash
git log --oneline
# d1c9a32 Revert "tres"
# c0be168 tres
# 0e74791 dois
# d9a58b3 um
```

O commit `tres` continua no histórico, e o conteúdo dele sai do arquivo.

## Compare com `reset`

```bash
git reset --hard HEAD~1
```

Isso apaga o commit do histórico local. Se ele já foi enviado, o próximo `git push` vai exigir `--force` e afeta o time.

| Situação | Use |
|---|---|
| Commit só local | `git reset` |
| Commit já enviado | `git revert` |

## Conflito ao reverter commit antigo

Reverter um commit do meio, como `git revert HEAD~1`, pode dar conflito se commits posteriores mexeram nas mesmas linhas. Nesse caso o Git para, e você resolve o conflito ou cancela:

```bash
git revert --abort
```

Testado no Git 2.56 numa pasta temporária.
