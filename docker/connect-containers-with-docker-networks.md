---
title: "Conectar containers pelo nome com redes do Docker"
author: "bw3sley"
slug: "connect-containers-with-docker-networks"
tags:
  - docker
  - network
  - containers
created_at: "2024-05-21"

---

# Conectar containers pelo nome com redes do Docker

Containers na **mesma rede criada por você** se enxergam pelo nome do container, graças a um DNS interno do Docker. Não precisa descobrir IP.

## Criar a rede e subir os containers

```bash
docker network create rede-loja

docker run -d --name api-loja --network rede-loja minha-api
docker run -d --name painel --network rede-loja meu-painel
```

Dentro do `painel`, o endereço da API é `http://api-loja:8080`.

## Teste

Um container qualquer na mesma rede acessa a API pelo nome:

```bash
docker run --rm --network rede-loja alpine:3.19 wget -qO- http://api-loja:8080
# pedidos ok
```

Na rede padrão (`bridge`), o mesmo nome **não** resolve:

```bash
docker run --rm alpine:3.19 wget -qO- -T 3 http://api-loja:8080
# wget: bad address 'api-loja:8080'
```

Este é o motivo de criar uma rede própria. A rede padrão não tem a resolução por nome.

## Ver a rede

```bash
docker network ls --filter name=rede-loja
# NAME        DRIVER
# rede-loja   bridge

docker network inspect rede-loja --format '{{range .Containers}}{{.Name}} {{end}}'
# api-loja
```

## Conectar um container que já existe

```bash
docker network connect rede-loja outro-container
docker network disconnect rede-loja outro-container
```

Um container pode ficar em mais de uma rede. Útil para separar o banco, acessível só pela API, do que fica exposto.

## Portas: `-p` não é necessário entre containers

Entre containers na mesma rede, a porta interna (`8080`) já está acessível. O `-p` só é necessário para acessar de fora do Docker, como pelo navegador:

```bash
docker run -d --name api-loja --network rede-loja -p 3000:8080 minha-api
```

## Remover

```bash
docker rm -f api-loja
docker network rm rede-loja
```

A rede só pode ser removida depois que os containers conectados saírem dela.

## No Docker Compose

O Compose cria uma rede por projeto e os serviços se chamam pelo nome do serviço.

Executado no Docker 29, com `alpine:3.19` e um servidor simples de teste (`nc`). As imagens `minha-api` e `meu-painel` são fictícias.
