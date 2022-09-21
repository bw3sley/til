---
title: "Executar um comando para cada linha com xargs"
author: "bw3sley"
slug: "run-a-command-for-each-line-with-xargs"
tags:
  - bash
  - cli
created_at: "2022-09-20"

---

# Executar um comando para cada linha com xargs

`xargs` lê itens da entrada e os transforma em argumentos de outro comando.

```bash
printf 'a.txt\nb.txt\n' | xargs -I{} echo "arquivo {}"
# arquivo a.txt
# arquivo b.txt

printf '1\n2\n3\n' | xargs -n1 echo "n:"
# n: 1
# n: 2
# n: 3

printf 'x y\n' | xargs echo
# x y
```

- `-I{}` troca `{}` pelo item, rodando o comando uma vez por linha.
- `-n1` envia um item por execução.
- Sem opções, junta todos os itens em um só comando.

Um uso comum é apagar ou processar arquivos encontrados:

```bash
find . -name "*.log" -print0 | xargs -0 rm
```

`-print0` com `-0` protege nomes com espaços.
