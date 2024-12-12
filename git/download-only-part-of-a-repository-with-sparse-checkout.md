---
title: "Baixar só parte de um repositório com `git sparse-checkout`"
author: "bw3sley"
slug: "download-only-part-of-a-repository-with-sparse-checkout"
tags:
  - git
  - sparse-checkout
  - monorepo
created_at: "2024-12-12"

---

# Baixar só parte de um repositório com `git sparse-checkout`

O `sparse-checkout` deixa o Git criar na pasta de trabalho só as pastas que você pediu. Em um monorepo grande, você abre só o que precisa, como `api/`.

## Exemplo

Suponha um repositório com `api/`, `web/`, `docs/` e `README.md`.

```bash
git clone --no-checkout <url> loja
cd loja
git sparse-checkout set --cone api
git checkout main
ls
# README.md  api
```

Os arquivos de `web/` e `docs/` ficam **fora da pasta de trabalho**, embora continuem no histórico.

## Ajustando depois

```bash
git sparse-checkout list          # api
git sparse-checkout add docs      # agora api e docs
ls                                # README.md  api  docs
git sparse-checkout disable       # volta a mostrar tudo
```

## O modo `--cone`

Com `--cone`, você informa **pastas** (não padrões), e o Git faz o cálculo de forma rápida. Os arquivos da raiz, como o `README.md`, sempre aparecem.

## Menos dados também

Combine com `--filter=blob:none` para não baixar o conteúdo dos arquivos que você não usa:

```bash
git clone --filter=blob:none --no-checkout <url> loja
```

Os arquivos que você não pediu só são baixados se você precisar deles depois.

## Cuidados

- Não é uma permissão: quem tem o repositório pode desativar o filtro e ver tudo.
- Comandos como `git grep` e `git status` agem só sobre o que está na pasta de trabalho.

## Teste

Executado no Git 2.56 com um repositório local: o `set --cone api` mostrou só `README.md` e `api`, o `add docs` incluiu `docs`, e o `disable` trouxe `web` de volta. A opção `--filter=blob:none` segue a documentação e não foi executada.
