---
title: "Descobrir quem alterou uma linha com git blame"
author: "bw3sley"
slug: "find-line-author-with-git-blame"
tags:
  - git
  - history
created_at: "2022-11-29"

---

# Descobrir quem alterou uma linha com git blame

`git blame` mostra, linha por linha, qual commit e qual pessoa alterou o trecho pela última vez. Com `-L` é possível limitar o resultado a um intervalo de linhas.

```bash
git blame -L 2,2 calc.js
# df1ee6e (Ana 2022-11-29 19:55:10 -0300 2)   return items.reduce((sum, i) => sum - i.price, 0);
```

O primeiro campo é o hash do commit. Com ele, `git show` exibe a mensagem e o diff completos para entender o motivo da mudança.

```bash
git show df1ee6e
```

Para mostrar o e-mail no lugar do nome, use `-e`. Para ignorar mudanças de espaço em branco, use `-w`.

```bash
git blame -L 1,3 -e -w calc.js
```
