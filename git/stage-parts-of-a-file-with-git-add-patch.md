---
title: "Separar alterações em commits diferentes com `git add -p`"
author: "bw3sley"
slug: "stage-parts-of-a-file-with-git-add-patch"
tags:
  - git
  - staging
  - commit
created_at: "2024-04-16"

---

# Separar alterações em commits diferentes com `git add -p`

Às vezes você mexeu em um arquivo para duas coisas diferentes e quer dois commits. O `git add -p` (de *patch*) deixa escolher quais trechos entram no stage.

## Exemplo

Em `loja.js`, três alterações em pontos diferentes: o cálculo do frete (a mudança que queremos commitar), o imposto e um `console.log` de depuração.

```bash
git diff --stat
#  loja.js | 7 ++++---
```

## Escolher os trechos

```bash
git add -p
```

O Git mostra cada trecho (*hunk*) e pergunta o que fazer:

```text
@@ -1,5 +1,5 @@
 function frete(cep) {
-  return 20;
+  return cep.startsWith("5") ? 10 : 20;
 }
(1/3) Stage this hunk [y,n,q,a,d,k,K,j,J,g,/,e,p,P,?]?
```

Respondendo `y` para o primeiro trecho e `n` para os outros dois:

```bash
git status --short
# MM loja.js
```

`MM` indica que o arquivo tem parte no stage e parte fora dele. O stage contém só a alteração do frete:

```bash
git diff --cached
# -  return 20;
# +  return cep.startsWith("5") ? 10 : 20;

git commit -m "feat: frete por região"
git status --short
#  M loja.js   (as outras duas alterações continuam no diretório de trabalho)
```

## Respostas mais usadas

| Tecla | O que faz |
|---|---|
| `y` | coloca o trecho no stage |
| `n` | pula o trecho |
| `s` | divide o trecho em partes menores |
| `e` | edita o trecho na mão |
| `q` | sai sem tratar os próximos trechos |
| `?` | mostra a ajuda |

## Trechos que o Git não separa

Alterações muito próximas (a menos de 3 linhas) caem no **mesmo** trecho. Nesse caso use `s` para dividir. Se ainda assim não separar, use `e` e apague à mão as linhas que não devem entrar.

## Conferir antes de commitar

Revise sempre o que foi para o stage:

```bash
git diff --cached
```

Executado no Git 2.56, em um repositório temporário.
