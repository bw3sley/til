---
title: "Ler argumentos da linha de comando com sys.argv"
author: "bw3sley"
slug: "read-command-line-arguments-with-sys-argv"
tags:
  - python
  - terminal
created_at: "2022-10-18"

---

# Ler argumentos da linha de comando com sys.argv

`sys.argv` contém o nome do script no índice 0 e os argumentos passados a partir do índice 1.

```python
# show_file.py
import sys

filename = sys.argv[1] if len(sys.argv) > 1 else "notes.txt"
print(filename)
```

Ao executar `python show_file.py report.txt`, a saída é `report.txt`. Sem argumento, o script usa `notes.txt`.
