---
title: "Persistir dados com `docker volume`"
author: "bw3sley"
slug: "persist-data-with-docker-volumes"
tags:
  - docker
  - volumes
  - storage
created_at: "2023-11-24"

---

# Persistir dados com `docker volume`

Dentro de um container, tudo que é gravado some quando ele é removido. Um **volume** guarda os dados fora do container, e eles sobrevivem.

## Criar e listar

```bash
docker volume create pedidos-dados
docker volume ls
# DRIVER    VOLUME NAME
# local     pedidos-dados
```

## Usar o volume em um container

```bash
docker run --rm -v pedidos-dados:/dados alpine sh -c 'echo "pedido 1" > /dados/pedidos.txt'
```

`-v nome:/caminho` liga o volume a uma pasta dentro do container. Com `--rm`, esse container some ao terminar, mas o arquivo continua no volume.

## Os dados sobrevivem

```bash
docker run --rm -v pedidos-dados:/dados alpine cat /dados/pedidos.txt
# pedido 1
```

Um container novo, com o mesmo volume, enxerga o arquivo.

## Exemplo comum: banco de dados

```bash
docker run -d --name banco   -e POSTGRES_PASSWORD=senha   -v banco-dados:/var/lib/postgresql/data   postgres:16
```

Sem o `-v`, apagar o container apaga o banco. Com ele, o container pode ser recriado (para atualizar a versão, por exemplo) e os dados continuam lá.

## Volume nomeado ou pasta do computador

```bash
# volume nomeado: o Docker gerencia onde fica
-v banco-dados:/var/lib/postgresql/data

# bind mount: uma pasta sua (caminho absoluto)
-v /caminho/da/pasta:/dados
```

Use o volume nomeado para dados da aplicação (como banco de dados). Use o bind mount quando você quer ver ou editar os arquivos no seu computador, como o código durante o desenvolvimento.

## Inspecionar e remover

```bash
docker volume inspect pedidos-dados
docker volume rm pedidos-dados
```

Remover um volume apaga os dados de vez. Um volume em uso por um container não pode ser removido.

Executado no Docker 29 com a imagem `alpine`. O exemplo do Postgres não foi executado.
