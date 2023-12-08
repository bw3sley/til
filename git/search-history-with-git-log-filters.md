---
title: "Buscar no histórico com os filtros do `git log`"
author: "bw3sley"
slug: "search-history-with-git-log-filters"
tags:
  - git
  - log
  - history
created_at: "2023-12-08"

---

# Buscar no histórico com os filtros do `git log`

Num repositório grande, `git log` puro é inútil. Os filtros respondem "quem mexeu nisso?", "quando isso apareceu?" e "o que mudou nesse período?".

## Histórico de exemplo

```bash
git log --oneline
# a553522 refactor: move frete para arquivo proprio
# f5a30ad feat: adiciona frete fixo
# 9498b7a docs: atualiza README
# db4c41f fix: corrige desconto do pedido
# fb7600d feat: cria calculo de pedido
```

## Por autor

```bash
git log --author=Ana --oneline
# a553522 refactor: move frete para arquivo proprio
# 9498b7a docs: atualiza README
# fb7600d feat: cria calculo de pedido
```

## Por período

```bash
git log --since="2023-11-15" --until="2023-12-05" --format='%h %ad %s' --date=short
# f5a30ad 2023-12-04 feat: adiciona frete fixo
# 9498b7a 2023-11-20 docs: atualiza README
```

## Pela mensagem

```bash
git log --grep="desconto" -i --oneline
# db4c41f fix: corrige desconto do pedido
```

`-i` ignora maiúsculas e minúsculas.

## Pelo conteúdo do código: `-S`

```bash
git log -S"0.15" --oneline
# a553522 refactor: move frete para arquivo proprio
# db4c41f fix: corrige desconto do pedido
```

`-S` mostra os commits em que **a quantidade de ocorrências** do texto mudou. Aqui, `db4c41f` introduziu o `0.15` e `a553522` o removeu junto com o arquivo. É o jeito de descobrir "quando essa linha apareceu e quando sumiu".

## Por arquivo

```bash
git log --oneline -- README.md
# 9498b7a docs: atualiza README
# fb7600d feat: cria calculo de pedido
```

O `--` separa as opções dos caminhos.

## Combinar filtros

Filtros de tipos diferentes se somam (E lógico): o commit precisa passar por todos.

```bash
git log --author=Bruno --grep=feat --oneline
# f5a30ad feat: adiciona frete fixo
```

Só o commit de Bruno cuja mensagem tem "feat" aparece.

## Formato personalizado

```bash
git log --format='%an | %ad | %s' --date=short
# Ana | 2023-12-07 | refactor: move frete para arquivo proprio
# Bruno | 2023-12-04 | feat: adiciona frete fixo
# ...
```

Executado no Git 2.56 num repositório temporário.
