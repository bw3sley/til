---
title: "Rodar verificações antes do commit com git hooks"
author: "bw3sley"
slug: "run-checks-before-commit-with-git-hooks"
tags:
  - git
  - hooks
created_at: "2022-09-12"

---

# Rodar verificações antes do commit com git hooks

Hooks são scripts que o Git executa em momentos do fluxo. O `pre-commit` roda antes de criar o commit e, se sair com código diferente de zero, o commit é cancelado.

```bash
# .git/hooks/pre-commit  (precisa de permissão de execução)
#!/bin/sh
echo "pre-commit: rodando checagens"

if grep -q "TODO" new.js; then
  echo "TODO encontrado"
  exit 1
fi

exit 0
```

```bash
chmod +x .git/hooks/pre-commit

git commit -m "feat: ajuste"
# pre-commit: rodando checagens
# TODO encontrado
# (o commit não é criado)
```

Pontos de atenção:

- A pasta `.git/hooks` **não** é versionada. Para compartilhar com o time, use `git config core.hooksPath .githooks` ou ferramentas como Husky.
- `git commit --no-verify` ignora o hook.
- Outros ganchos úteis: `commit-msg` (validar a mensagem) e `pre-push`.
