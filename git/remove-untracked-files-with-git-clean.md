---
title: "Remover arquivos não rastreados com `git clean`"
author: "bw3sley"
slug: "remove-untracked-files-with-git-clean"
tags:
  - git
  - cleanup

created_at: "2023-02-27"

---

# Remover arquivos não rastreados com `git clean`

`git clean` apaga arquivos que o Git não rastreia, como builds e logs. Como o que ele apaga não volta, rode primeiro com `-n`.

## Simular antes de apagar

```bash
git clean -n
# Would remove .env.local
# Would remove tmp.log
```

Por padrão, pastas não entram. Para incluir:

```bash
git clean -nd
# Would remove .env.local
# Would remove out/
# Would remove tmp.log
```

## Apagar de verdade

```bash
git clean -fd
# Removing .env.local
# Removing out/
# Removing tmp.log
```

`-f` (force) é obrigatório. Sem ele, o Git recusa.

## Cuidados

- Arquivos do `.gitignore` não são removidos. Para incluí-los, adicione `-x`; para remover **só** eles, use `-X`.
- Um `.env.local` não rastreado também é apagado, como mostrou o exemplo. Leia a lista do `-n` com atenção.

Testado no Git 2.56 numa pasta temporária.
