---
title: "Sincronizar pastas com rsync"
author: "bw3sley"
slug: "copy-files-efficiently-with-rsync"
tags:
  - bash
  - cli
created_at: "2022-10-07"

---

# Sincronizar pastas com rsync

`rsync` copia apenas o que mudou, localmente ou por SSH, o que o torna melhor que `cp` e `scp` para repetir cópias.

```bash
rsync -avz ./dist/ usuario@servidor:/var/www/app/
```

- `-a`: modo arquivo (preserva permissões, datas e links).
- `-v`: mostra o que está sendo copiado.
- `-z`: comprime na transferência.

Antes de rodar, simule com `--dry-run`:

```bash
rsync -avz --dry-run ./dist/ usuario@servidor:/var/www/app/
```

Para deixar o destino idêntico à origem (apagando o que não existe mais na origem):

```bash
rsync -avz --delete ./dist/ usuario@servidor:/var/www/app/
```

A barra no final da origem importa: `dist/` copia o **conteúdo** da pasta, e `dist` copia a pasta em si. `--delete` apaga arquivos do destino, então use `--dry-run` antes. Este exemplo não foi executado, porque o `rsync` não está instalado neste ambiente.
