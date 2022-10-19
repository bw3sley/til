---
title: "Gravar texto em um arquivo com open e with"
author: "bw3sley"
slug: "write-text-files-with-open"
tags:
  - python
  - filesystem
created_at: "2022-10-19"

---

# Gravar texto em um arquivo com open e with

Use `open` com o modo `w` e um bloco `with` para gravar texto e fechar o arquivo ao sair do bloco.

```python
with open("notes.txt", "w", encoding="utf-8") as file:
    file.write("Olá, Python!")
```

O modo `w` substitui o conteúdo se o arquivo já existir.
