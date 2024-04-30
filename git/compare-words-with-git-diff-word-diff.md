---
title: "Comparar palavra por palavra com `git diff --word-diff`"
author: "bw3sley"
slug: "compare-words-with-git-diff-word-diff"
tags:
  - git
  - diff
  - review
created_at: "2024-04-30"

---

# Comparar palavra por palavra com `git diff --word-diff`

O `git diff` normal compara linha inteira. Em textos longos, em que só uma palavra mudou, fica difícil ver o que mudou. O `--word-diff` marca só as palavras alteradas.

## O problema

```bash
git diff
# -O pedido 1042 do cliente Ana foi pago em 2024-03-01 com cartão
# +O pedido 1042 do cliente Ana foi pago em 2024-03-05 com boleto
```

A linha inteira aparece como removida e adicionada, embora só duas palavras tenham mudado.

## Com `--word-diff`

```bash
git diff --word-diff
# O pedido 1042 do cliente Ana foi pago em [-2024-03-01-]{+2024-03-05+} com [-cartão-]{+boleto+}
```

- `[-texto-]` é o que foi removido.
- `{+texto+}` é o que foi adicionado.

## Com cores

```bash
git diff --color-words
```

Mostra a mesma comparação sem os colchetes: palavras removidas em vermelho e adicionadas em verde, na mesma linha.

## Outros formatos

- `--word-diff=color`: igual ao `--color-words`.
- `--word-diff=plain`: o formato com `[-...-]` e `{+...+}` (é o padrão quando se usa só `--word-diff`).
- `--word-diff=porcelain`: formato para outros programas lerem.

## Quando ajuda

- Revisar documentação, README e textos de e-mail versionados.
- Ver mudanças em arquivos de configuração com linhas longas.
- Conferir uma troca de valor dentro de uma linha de CSV.

## Cuidado: o que é "palavra"

Por padrão, o Git separa palavras por espaço. Em código, isso pode agrupar símbolos de um jeito pouco útil. O `--word-diff-regex=<regex>` define o que conta como palavra:

```bash
git diff --word-diff-regex='[A-Za-z0-9_]+'
```

Funciona também em `git show` e `git log -p`.

Executado no Git 2.56, em um repositório temporário. O `--word-diff-regex` foi apenas citado, sem execução.
