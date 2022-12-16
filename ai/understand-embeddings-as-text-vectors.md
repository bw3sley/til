---
title: "Entender embeddings como vetores de texto"
author: "bw3sley"
slug: "understand-embeddings-as-text-vectors"
tags:
  - ai
  - embeddings
  - busca
created_at: "2022-12-16"

---

# Entender embeddings como vetores de texto

Um embedding transforma um texto em uma **lista de números** (um vetor) que representa o significado dele. Textos com significado parecido ficam com vetores próximos, o que permite buscar por sentido e não apenas por palavras iguais.

O exemplo abaixo usa vetores **inventados, só para ilustrar**; um modelo de embeddings real gera centenas de números por texto.

```python
import math

def cosine_similarity(a, b):
    dot = sum(x * y for x, y in zip(a, b))
    norm_a = math.sqrt(sum(x * x for x in a))
    norm_b = math.sqrt(sum(y * y for y in b))
    return dot / (norm_a * norm_b)

# vetores ilustrativos (eixos fictícios: [animal, tecnologia, comida])
embeddings = {
    "gato": [0.9, 0.0, 0.1],
    "cachorro": [0.8, 0.1, 0.1],
    "notebook": [0.0, 0.9, 0.0],
    "pizza": [0.0, 0.0, 0.9],
}

query = embeddings["gato"]

ranking = sorted(
    ((word, cosine_similarity(query, vector))
     for word, vector in embeddings.items() if word != "gato"),
    key=lambda item: item[1],
    reverse=True,
)

for word, score in ranking:
    print(f"{word}: {score:.2f}")
```

Saída:

```text
cachorro: 0.99
pizza: 0.11
notebook: 0.00
```

A **similaridade de cosseno** mede o quanto dois vetores apontam na mesma direção: perto de `1` é muito parecido, perto de `0` não tem relação. "Cachorro" fica próximo de "gato" mesmo sem compartilhar nenhuma letra em comum.
