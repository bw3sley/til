---
title: "Ler arquivos de configuração TOML com `tomllib`"
author: "bw3sley"
slug: "read-config-files-with-tomllib"
tags:
  - python
  - toml
  - stdlib
created_at: "2024-08-06"

---

# Ler arquivos de configuração TOML com `tomllib`

Desde o Python 3.11, a biblioteca padrão lê TOML com o módulo `tomllib`. É o formato do `pyproject.toml`, e dá para usá-lo para configurar seus scripts sem instalar nada.

## Exemplo

```toml
# config.toml
[banco]
host = "localhost"
porta = 5432

[app]
debug = true
desde = 2024-08-06
tags = ["a", "b"]
```

```python
import tomllib

with open("config.toml", "rb") as f:   # modo binário é obrigatório
    config = tomllib.load(f)

config["banco"]["porta"]   # 5432 (int, não string)
config["app"]["desde"]     # datetime.date(2024, 8, 6)
```

Para texto que já está em uma string, use `loads`:

```python
tomllib.loads('[app]\ndebug = true')
# {'app': {'debug': True}}
```

O TOML tem tipos: `true` vira `True`, números viram `int` ou `float` e datas viram `date` ou `datetime`. Em um `.env` tudo seria string.

## Erros

Um arquivo inválido levanta `tomllib.TOMLDecodeError`, por exemplo para uma chave repetida ("Cannot overwrite a value") ou um valor sem aspas ("Invalid value").

## Cuidados

- `tomllib` **só lê**. Para gravar, é preciso uma biblioteca externa, como `tomli-w`.
- `load` pede um arquivo aberto em modo binário (`"rb"`). Abrir em modo texto gera `TypeError`.
- Não guarde segredos no arquivo versionado.

Executado no Python 3.12, incluindo os erros de sintaxe.
