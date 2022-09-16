---
title: "Parar de rastrear um arquivo já commitado"
author: "bw3sley"
slug: "stop-tracking-a-file-with-gitignore-and-git-rm-cached"
tags:
  - git
  - gitignore
created_at: "2022-09-15"

---

# Parar de rastrear um arquivo já commitado

Adicionar um arquivo ao `.gitignore` não adianta se ele já foi commitado, pois o Git continua rastreando. É preciso tirá-lo do índice sem apagar o arquivo.

```bash
echo ".env" >> .gitignore

git rm --cached .env      # remove do controle, mas mantém o arquivo no disco
git status --short
# D  .env
# ?? .gitignore

git commit -m "chore: stop tracking .env"
```

`--cached` é o que preserva o arquivo local. Sem ele, o arquivo também é apagado do disco. Para uma pasta, use `git rm -r --cached pasta/`.

O arquivo continua no histórico dos commits antigos. Se ele tinha um segredo, como uma senha ou um token, troque o segredo: remover do índice não apaga o passado.
