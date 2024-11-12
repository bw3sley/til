---
title: "Reaproveitar resoluções de conflito com `git rerere`"
author: "bw3sley"
slug: "reuse-conflict-resolutions-with-git-rerere"
tags:
  - git
  - merge
  - conflitos
created_at: "2024-11-12"

---

# Reaproveitar resoluções de conflito com `git rerere`

O `rerere` ("reuse recorded resolution") grava como você resolveu um conflito e **repete a mesma resolução** se o mesmo conflito aparecer de novo.

## Ligando

```bash
git config rerere.enabled true
```

Use `--global` para valer em todos os repositórios.

## Exemplo

Duas branches mudam a mesma linha de um arquivo de preços:

```bash
git merge desconto-a
# CONFLICT (content): Merge conflict in p.txt
# Recorded preimage for 'p.txt'
```

Você resolve, faz `git add` e confirma o merge:

```bash
# Recorded resolution for 'p.txt'.
```

Se você desfizer o merge e tentar de novo:

```bash
git reset --hard HEAD~1
git merge desconto-a
# Resolved 'p.txt' using previous resolution.
```

O arquivo já vem com o seu texto, **mas o Git não faz `git add` sozinho**: o arquivo continua marcado como em conflito (`UU`) até você revisar e adicionar.

## Quando ajuda

- Você refaz o `rebase` de uma branch longa várias vezes e os mesmos conflitos voltam.
- Você testa um merge, descarta e refaz.
- Você mantém uma branch de integração que é recriada com frequência.

## Comandos úteis

```bash
git rerere status   # arquivos que o rerere está acompanhando
git rerere diff     # o que mudou até agora na resolução
git rerere forget caminho/arquivo   # esquece uma resolução ruim
```

As resoluções ficam em `.git/rr-cache`.

## Cuidado

Uma resolução errada gravada **se repete**. Se perceber que errou, use `git rerere forget` e resolva de novo.

## Teste

Executado no Git 2.56: o conflito gravou a resolução, o segundo merge foi resolvido com a anterior e o arquivo ficou como `UU`. Os comandos `status`, `diff` e `forget` seguem a documentação e não foram todos rodados.
