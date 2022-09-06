---
title: "Comparar alterações com git diff"
author: "bw3sley"
slug: "compare-changes-with-git-diff"
tags:
  - git
  - diff
created_at: "2022-09-05"

---

# Comparar alterações com git diff

`git diff` mostra o que mudou. Sem argumentos, compara o diretório de trabalho com o que está na área de stage.

```bash
git diff                       # alterações ainda não adicionadas
git diff --staged              # o que já está no stage e entrará no commit
git diff --stat                # só o resumo por arquivo
git diff main..feat            # diferença entre duas branches
git diff --name-only main feat # só os nomes dos arquivos alterados
```

Exemplo de saída:

```text
diff --git a/app.js b/app.js
@@ -1 +1,2 @@
 a
+b
```

As linhas com `+` foram adicionadas e as com `-` removidas. Para um arquivo específico, passe o caminho depois de `--`:

```bash
git diff -- app.js
```
