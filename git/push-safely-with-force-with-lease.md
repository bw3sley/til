---
title: "Reescrever uma branch com `--force-with-lease`"
author: "bw3sley"
slug: "push-safely-with-force-with-lease"
tags:
  - git
  - push
  - rebase
created_at: "2024-07-16"

---

# Reescrever uma branch com `--force-with-lease`

Depois de um `rebase` ou `commit --amend`, o `git push` é recusado, pois o histórico local não é mais continuação do remoto. A saída comum é `--force`, mas ele **apaga** o que outra pessoa tenha enviado. O `--force-with-lease` só sobrescreve se o remoto ainda estiver como você o viu pela última vez.

## O cenário

A Ana publica a branch `feature`. A Bia baixa e envia um commit dela. A Ana, sem saber, reescreve seu commit local:

```bash
# na máquina da Ana
git commit --amend -m "feat: ana 1 reescrito"
git push origin feature
# ! [rejected]  (non-fast-forward)
```

Um `--force` agora **apagaria o commit da Bia**.

## Com `--force-with-lease`

```bash
git push --force-with-lease origin feature
# ! [rejected]        feature -> feature (stale info)
```

O Git comparou o remoto com a sua cópia dele (`origin/feature`). Como o remoto tem um commit que a Ana nunca viu, recusou ("*stale info*": informação desatualizada).

Se o remoto estiver como você o viu, o push passa. É o caso normal de reescrever a **sua** branch depois de um rebase.

## A armadilha: o `git fetch` anula a proteção

```bash
git fetch
git push --force-with-lease origin feature
# + 74cb0dd...25ad261 feature -> feature (forced update)
```

Depois do `fetch`, o `origin/feature` da Ana já inclui o commit da Bia. O "lease" confere o estado e vê tudo em ordem, mesmo que ela não tenha **olhado** o commit. O resultado: o commit da Bia foi sobrescrito.

Isso acontece também quando o editor ou uma ferramenta faz *fetch* automático em segundo plano.

## A forma segura: informar o commit esperado

Diga qual commit você espera encontrar no remoto:

```bash
ESPERADO=$(git rev-parse origin/feature)   # guarde ANTES de fetch ou rebase

# ... rebase, fetch etc.

git push --force-with-lease=feature:$ESPERADO origin feature
# ! [rejected]        feature -> feature (stale info)
```

Se o remoto mudou desde o `ESPERADO`, o push é recusado, mesmo após o `fetch`.

## Opções relacionadas

- `--force-if-includes`: só aceita o push se o seu histórico local **inclui** os commits do remoto. Dá uma proteção extra contra o caso do `fetch`.
- `git config --global alias.pushf "push --force-with-lease"` para usar no dia a dia.

## Regra prática

- Branch compartilhada (`main`): nunca force.
- Branch sua de pull request: `--force-with-lease`.
- Não use `--force` puro, a não ser que você tenha certeza absoluta de que ninguém mais enviou nada.

Executado no Git 2.56, com um repositório remoto local e dois clones (Ana e Bia). Todas as saídas vieram dessa simulação, e o `--force-if-includes` foi apenas citado.
