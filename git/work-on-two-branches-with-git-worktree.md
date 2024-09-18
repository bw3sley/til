---
title: "Trabalhar em duas branches ao mesmo tempo com `git worktree`"
author: "bw3sley"
slug: "work-on-two-branches-with-git-worktree"
tags:
  - git
  - branches
  - workflow
created_at: "2024-09-19"

---

# Trabalhar em duas branches ao mesmo tempo com `git worktree`

Quando você está no meio de uma tarefa e chega um bug urgente, o caminho comum é `git stash` e trocar de branch. O `git worktree` cria **outra pasta** ligada ao mesmo repositório, com outra branch aberta. Você não mexe no que já estava em andamento.

## Exemplo: correção urgente no frete

```bash
git worktree add ../loja-hotfix -b hotfix/frete
# Preparing worktree (new branch 'hotfix/frete')
# HEAD is now at 83b2207 init
```

```bash
git worktree list
# .../loja         83b2207 [main]
# .../loja-hotfix  83b2207 [hotfix/frete]
```

Agora `../loja-hotfix` é uma pasta normal, com a branch `hotfix/frete`. Edite, rode os testes e faça `commit` por lá. O histórico e os objetos são compartilhados com o repositório principal, então não há um segundo `clone`.

## Uma branch por pasta

O Git não deixa a mesma branch aberta em duas pastas:

```bash
git worktree add ../loja-outra hotfix/frete
# fatal: 'hotfix/frete' is already used by worktree at '.../loja-hotfix'
```

## Terminar

```bash
git worktree remove ../loja-hotfix
git worktree list
# .../loja  83b2207 [main]
```

A branch continua existindo. Se ela tiver commits que não estão em outra branch, `git branch -d hotfix/frete` recusa com `the branch 'hotfix/frete' is not fully merged`. Faça o merge antes ou use `-D` se quiser mesmo descartar.

Se você apagou a pasta na mão, `git worktree prune` limpa o registro.

## Cuidados

- Cada pasta tem sua cópia dos arquivos. Dependências como `node_modules` precisam ser instaladas em cada uma.
- Pelas regras da documentação, `git worktree remove` recusa remover pasta com alterações não commitadas, e `--force` força. Esse caso não foi testado aqui.
- Servidor de desenvolvimento e portas: duas pastas rodando juntas podem disputar a mesma porta.

Executado no Git 2.56, em um repositório de teste.
