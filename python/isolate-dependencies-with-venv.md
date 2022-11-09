---
title: "Isolar dependências do projeto com venv"
author: "bw3sley"
slug: "isolate-dependencies-with-venv"
tags:
  - python
  - environment
created_at: "2022-11-09"

---

# Isolar dependências do projeto com venv

Um ambiente virtual dá a cada projeto o seu próprio Python e seus pacotes, sem conflito com os outros.

```bash
python -m venv .venv              # cria a pasta .venv

source .venv/bin/activate         # Linux e macOS
.venv\Scripts\activate           # Windows (cmd)

pip install requests
pip freeze > requirements.txt     # salva as versões instaladas

deactivate                        # sai do ambiente
```

Para recriar o ambiente em outra máquina:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Em um ambiente novo, `pip freeze` retorna vazio: ele lista só o que foi instalado ali. Coloque `.venv/` no `.gitignore`, pois a pasta não deve ser versionada.
