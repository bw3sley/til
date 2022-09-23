---
title: "Processar colunas de texto com awk"
author: "bw3sley"
slug: "process-columns-with-awk"
tags:
  - bash
  - cli
created_at: "2022-09-22"

---

# Processar colunas de texto com awk

`awk` divide cada linha em campos e permite filtrar, somar e agrupar. `-F` define o separador.

```text
# o.csv
Ana,50
Bruno,30
Ana,20
```

```bash
# Total por cliente
awk -F, '{ t[$1] += $2 } END { for (k in t) print k, t[k] }' o.csv | sort
# Ana 70
# Bruno 30

# Clientes com valor maior que 25
awk -F, '$2 > 25 { print $1 }' o.csv
# Ana
# Bruno

# Somar a segunda coluna pulando o cabeçalho (primeira linha)
awk -F, 'NR > 1 { s += $2 } END { print s }' o.csv
# 50
```

`$1`, `$2` são os campos, `NR` é o número da linha e `END` roda após a última linha. A ordem de `for (k in t)` não é garantida, por isso o `sort`.
