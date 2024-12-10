---
title: "Verificar e formatar código Python com `ruff`"
author: "bw3sley"
slug: "lint-and-format-python-with-ruff"
tags:
  - python
  - ruff
  - lint
created_at: "2024-12-10"

---

# Verificar e formatar código Python com `ruff`

O `ruff` é um linter e formatador de Python escrito em Rust. Um só comando substitui, na prática, o `flake8`, o `isort` e o `black`, e roda bem rápido.

## Instalando

```bash
pip install ruff
```

## Verificando

```bash
ruff check .
```

Em um arquivo com imports sem uso, comparação com `None` e outros problemas, ele lista cada ocorrência com a linha e o código da regra (como `F401` para "importado e não usado"), e mostra a correção sugerida.

## Corrigindo sozinho

```bash
ruff check --fix .
```

Aplica as correções **seguras**: remove os imports que não são usados e reordena os imports. Algumas correções ele só aplica com `--unsafe-fixes`, porque podem mudar o comportamento (por exemplo, trocar `== None` por `is None`).

## Formatando

```bash
ruff format --diff arquivo.py     # só mostra o que mudaria
ruff format arquivo.py            # grava a mudança
```

Exemplo do `--diff`:

```diff
-def f(a,b):
+def f(a, b):
     x = 1
-    l = [ i for i in range(3) ]
-    if a == None: return b
+    l = [i for i in range(3)]
+    if a == None:
+        return b
```

## Escolhendo as regras

No `pyproject.toml`:

```toml
[tool.ruff.lint]
select = ["E", "F", "I", "UP"]
```

`E` e `F` são erros e problemas comuns, `I` organiza os imports e `UP` sugere sintaxe mais moderna do Python.

## Dica

Rode `ruff check` e `ruff format --check` na integração contínua. Assim, o estilo deixa de ser assunto de revisão de código.

## Executado

Executado com o ruff 0.17.8: `ruff check`, `ruff check --fix` (que removeu os imports sem uso e reordenou os restantes, deixando uma correção insegura pendente) e `ruff format --diff`, com o resultado acima. A configuração do `pyproject.toml` segue a documentação e não foi executada.
