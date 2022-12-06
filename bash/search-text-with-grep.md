---
title: "Buscar texto em arquivos com `grep`"
author: "bw3sley"
slug: "search-text-with-grep"
tags:
  - bash
  - busca
  - terminal
created_at: "2022-12-06"

---

# Buscar texto em arquivos com `grep`

`grep` procura linhas que contenham um texto. Com algumas opções, busca em pastas inteiras, ignora maiúsculas e mostra o número da linha.

Estrutura de exemplo:

```text
proj/
├── notes.txt      -> "Todo list" e "fazer deploy"
└── src/app.js     -> contém "// TODO: revisar"
```

```bash
# -r: busca em subpastas, -n: mostra o número da linha
grep -rn "todo" .
# (nada: a busca diferencia maiúsculas de minúsculas)

# -i: ignora maiúsculas e minúsculas
grep -rin "todo" .
# ./notes.txt:1:Todo list
# ./src/app.js:2:// TODO: revisar

# -l: mostra apenas os nomes dos arquivos
grep -rli "todo" .
# ./notes.txt
# ./src/app.js

# -c: conta as linhas que combinam
grep -c "console" src/app.js
# 1

# -v: mostra as linhas que NÃO contêm o texto
grep -v "const" src/app.js
# // TODO: revisar
# console.log(a);
```

Resumo das opções:

- **`-r`:** percorre pastas.
- **`-i`:** ignora maiúsculas.
- **`-n`:** mostra o número da linha.
- **`-l`:** lista só os arquivos.
- **`-c`:** conta as linhas.
- **`-v`:** inverte a busca.
