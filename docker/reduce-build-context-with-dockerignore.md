---
title: "Reduzir o contexto de build com `.dockerignore`"
author: "bw3sley"
slug: "reduce-build-context-with-dockerignore"
tags:
  - docker
  - build
  - performance
created_at: "2022-12-14"

---

# Reduzir o contexto de build com `.dockerignore`

Ao construir uma imagem, o Docker envia a pasta inteira como **contexto de build**. O arquivo `.dockerignore` lista o que deve ficar de fora, deixando o build mais rápido e evitando copiar arquivos que não deveriam ir para a imagem.

Arquivo `.dockerignore`, na mesma pasta do `Dockerfile`:

```text
node_modules
dist
.git
.env
*.log
Dockerfile
.dockerignore
```

Um `Dockerfile` que se beneficia disso:

```dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

CMD ["node", "src/index.js"]
```

- **`node_modules`:** as dependências são instaladas dentro da imagem pelo `npm install`; copiar a pasta local seria redundante e poderia incluir versões incompatíveis.
- **`.git`:** o histórico do repositório pode ser grande e não faz parte da aplicação.
- **`.env`:** evita que senhas e chaves entrem na imagem sem querer.
- **`*.log`:** arquivos de log não são necessários.

Com o contexto menor, a primeira linha do build (`Sending build context to Docker daemon`) mostra um tamanho muito reduzido, e o `COPY . .` deixa de invalidar o cache por causa de arquivos irrelevantes.
