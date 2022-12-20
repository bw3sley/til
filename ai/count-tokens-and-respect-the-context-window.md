---
title: "Entender tokens e a janela de contexto"
author: "bw3sley"
slug: "count-tokens-and-respect-the-context-window"
tags:
  - ai
  - tokens
  - contexto
created_at: "2022-12-20"

---

# Entender tokens e a janela de contexto

Modelos de linguagem não leem palavras, e sim **tokens**: pedaços de texto, que podem ser uma palavra, parte dela ou um sinal de pontuação. A **janela de contexto** é o limite de tokens que o modelo aceita de uma vez, somando a entrada e a resposta.

O exemplo usa uma **estimativa aproximada** (cerca de 4 caracteres por token), só para mostrar a ideia. Para o número exato, use o tokenizador do modelo.

```python
def estimate_tokens(text):
    return max(1, len(text) // 4)  # estimativa grosseira

def fit_in_context(messages, max_tokens, reserve_for_answer=200):
    budget = max_tokens - reserve_for_answer
    kept = []
    used = 0

    # percorre da mensagem mais recente para a mais antiga
    for message in reversed(messages):
        cost = estimate_tokens(message)
        if used + cost > budget:
            break
        kept.append(message)
        used += cost

    kept.reverse()
    return kept, used

history = [
    "Olá! Preciso de ajuda com um relatório de vendas.",
    "Claro. Qual período você quer analisar?",
    "O último trimestre, separado por região.",
    "Entendido. Vou considerar Norte, Sul, Leste e Oeste.",
]

kept, used = fit_in_context(history, max_tokens=230)

print(f"Mensagens mantidas: {len(kept)} de {len(history)}")
print(f"Tokens estimados: {used}")
```

Saída:

```text
Mensagens mantidas: 2 de 4
Tokens estimados: 23
```

Quando a conversa passa do limite, as mensagens mais antigas precisam ser cortadas ou resumidas. Por isso é importante **reservar espaço para a resposta**: ela também conta na janela.
