---
title: "Corrigir um commit antigo com `--fixup` e `--autosquash`"
author: "bw3sley"
slug: "squash-fixes-with-fixup-and-autosquash"
tags:
  - git
  - rebase
  - commit
created_at: "2024-05-31"

---

# Corrigir um commit antigo com `--fixup` e `--autosquash`

Achou um erro em um commit de três atrás? Em vez de criar um commit "corrige typo", use `git commit --fixup`. O Git junta a correção ao commit original no próximo `rebase`.

## Situação

```bash
git log --oneline
# 5ddff09 feat: aplica cupom
# 899e663 feat: calcula imposto
# c416590 feat: calcula frete
```

O frete tem um problema. Você corrige o arquivo e coloca no stage:

```bash
echo "frete por cep" > frete.txt
git add frete.txt
```

## Criar o commit de correção

```bash
git commit --fixup=c416590
git log --oneline
# f4c14aa fixup! feat: calcula frete
# 5ddff09 feat: aplica cupom
# 899e663 feat: calcula imposto
# c416590 feat: calcula frete
```

O Git criou um commit com a mensagem `fixup! feat: calcula frete`. O prefixo `fixup!` é como o rebase reconhece o alvo.

## Juntar com `--autosquash`

```bash
git rebase -i --autosquash c416590~1
```

O editor abre com a lista já organizada: o `fixup` fica logo abaixo do commit que ele corrige.

```text
pick 6a050c3 # feat: calcula frete
fixup de3b40d # fixup! feat: calcula frete
pick ab5b31e # feat: calcula imposto
pick e4f1e6a # feat: aplica cupom
```

Salve e feche. O resultado:

```bash
git log --oneline
# e4f1e6a feat: aplica cupom
# ab5b31e feat: calcula imposto
# 6a050c3 feat: calcula frete

cat frete.txt
# frete por cep
```

A correção entrou no commit do frete e o histórico ficou sem o commit de remendo.

## Deixar o autosquash como padrão

```bash
git config --global rebase.autoSquash true
```

Depois disso, basta `git rebase -i <base>`.

## Variações

- `git commit --fixup=amend:<commit>`: também permite reescrever a **mensagem** do commit alvo (cria `amend!`).
- `git commit --fixup=reword:<commit>`: só altera a mensagem, sem mudar arquivos (não aceita `-m`).
- `git commit --squash=<commit>`: parecido, mas abre o editor para combinar as mensagens.

## Cuidados

- O rebase reescreve os hashes. Não faça isso em commits que já foram enviados para uma branch compartilhada. Em uma branch sua, ao dar `push`, será preciso `--force-with-lease`.
- Se o commit mais antigo for o primeiro do repositório, use `git rebase -i --autosquash --root`.

Executado no Git 2.56, em um repositório temporário. O editor foi substituído por um comando para automatizar o teste.
