---
title: "Responder com seus dados usando RAG"
author: "bw3sley"
slug: "retrieve-context-with-rag"
tags:
  - ai
  - rag
  - busca
created_at: "2022-12-19"

---

# Responder com seus dados usando RAG

RAG (*Retrieval-Augmented Generation*) é buscar os trechos mais relevantes dos **seus documentos** e colocá-los no prompt, para o modelo responder com base neles em vez de depender só do que aprendeu no treinamento.

Fluxo:

1. **Preparar:** dividir os documentos em trechos e gerar um embedding de cada um.
2. **Buscar:** gerar o embedding da pergunta e achar os trechos mais próximos.
3. **Montar o prompt:** enviar a pergunta junto com esses trechos.
4. **Gerar:** o modelo responde usando o contexto recebido.

Exemplo simplificado, com busca por palavras em comum no lugar de embeddings, só para mostrar a estrutura:

```python
documents = [
    "O prazo de devolução é de 7 dias após o recebimento.",
    "O frete é grátis para compras acima de R$ 200.",
    "O suporte atende de segunda a sexta, das 9h às 18h.",
]

def retrieve(question, docs, limit=1):
    question_words = set(question.lower().replace("?", "").split())

    def score(doc):
        doc_words = set(doc.lower().replace(".", "").split())
        return len(question_words & doc_words)

    return sorted(docs, key=score, reverse=True)[:limit]

def build_prompt(question, context):
    context_text = "\n".join(f"- {text}" for text in context)
    return (
        "Responda usando apenas o contexto abaixo.\n\n"
        f"Contexto:\n{context_text}\n\n"
        f"Pergunta: {question}"
    )

question = "Qual é o prazo de devolução?"
context = retrieve(question, documents)

print(build_prompt(question, context))
```

Saída:

```text
Responda usando apenas o contexto abaixo.

Contexto:
- O prazo de devolução é de 7 dias após o recebimento.

Pergunta: Qual é o prazo de devolução?
```

Em um sistema real, a etapa `retrieve` usa embeddings e um banco de vetores, e o prompt montado é enviado ao modelo de linguagem.
