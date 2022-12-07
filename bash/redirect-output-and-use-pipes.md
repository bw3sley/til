---
title: "Redirecionar saída e usar pipes no terminal"
author: "bw3sley"
slug: "redirect-output-and-use-pipes"
tags:
  - bash
  - terminal
  - pipe
created_at: "2022-12-07"

---

# Redirecionar saída e usar pipes no terminal

O redirecionamento (`>`, `>>`, `2>`) envia a saída de um comando para um arquivo. O pipe (`|`) envia a saída de um comando como entrada do próximo.

```bash
# > cria ou sobrescreve o arquivo
echo "linha 1" > log.txt

# >> acrescenta ao final do arquivo
echo "linha 2" >> log.txt

cat log.txt
# linha 1
# linha 2

# 2> redireciona só as mensagens de erro
ls pasta-inexistente 2> errors.txt
cat errors.txt
# ls: cannot access 'pasta-inexistente': No such file or directory
```

Com o pipe, vários comandos pequenos formam uma solução maior:

```bash
printf 'a\nb\na\nc\na\nb\n' | sort | uniq -c | sort -rn
#       3 a
#       2 b
#       1 c

# quantos arquivos há na pasta
ls | wc -l
```

O último exemplo funciona em etapas:

1. `printf` gera as linhas.
2. `sort` as ordena, para as repetidas ficarem juntas.
3. `uniq -c` conta as repetições.
4. `sort -rn` ordena do maior para o menor número.

Cuidado: `>` apaga o conteúdo anterior do arquivo. Use `>>` quando quiser acrescentar.
