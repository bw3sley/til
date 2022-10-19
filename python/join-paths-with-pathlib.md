---
title: "Montar caminhos de arquivos com pathlib"
author: "bw3sley"
slug: "join-paths-with-pathlib"
tags:
  - python
  - filesystem
created_at: "2022-10-18"

---

# Montar caminhos de arquivos com pathlib

`Path` permite combinar segmentos com o operador `/`, usando a representação adequada à plataforma.

```python
from pathlib import Path

filename = Path("reports") / "2022" / "summary.txt"
print(filename)
# Linux/macOS: reports/2022/summary.txt
# Windows: reports\2022\summary.txt
```

O caminho é relativo ao diretório de trabalho e não precisa existir para ser criado como objeto.
