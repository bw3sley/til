---
title: "Ler um arquivo de texto linha por linha"
author: "bw3sley"
slug: "read-text-file-line-by-line"
tags:
  - python
  - filesystem
created_at: "2022-10-19"

---

# Ler um arquivo de texto linha por linha

Um arquivo aberto pode ser percorrido linha por linha, sem carregar todo o conteúdo de uma vez.

```python
with open("notes.txt", encoding="utf-8") as file:
    for line in file:
        print(line, end="")
```

`end=""` evita acrescentar outra quebra de linha às linhas que já terminam com ela.
