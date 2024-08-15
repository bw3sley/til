---
title: "Limitar memória e CPU de um container"
author: "bw3sley"
slug: "limit-container-memory-and-cpu"
tags:
  - docker
  - performance
  - containers
created_at: "2024-08-15"

---

# Limitar memória e CPU de um container

Por padrão, um container pode usar toda a memória e a CPU da máquina. Um vazamento em uma API pode derrubar o servidor inteiro. As opções `--memory` e `--cpus` colocam um teto.

## Exemplo

```bash
docker run -d --name api --memory=64m --cpus=0.5 alpine:3.19 sleep 60

docker inspect --format 'mem={{.HostConfig.Memory}} cpus={{.HostConfig.NanoCpus}} swap={{.HostConfig.MemorySwap}}' api
# mem=67108864 cpus=500000000 swap=134217728
```

- `--memory=64m` limita a 64 MiB (67108864 bytes).
- `--cpus=0.5` é meio núcleo (`NanoCpus` = 500000000).
- Repare no `swap`: com só `--memory`, o swap permitido é o **dobro** (128 MiB). Para travar de verdade, use `--memory-swap` igual a `--memory`.

## Acompanhar o consumo

```bash
docker stats --no-stream api
# name=api cpu=0.00% mem=1.879MiB / 64MiB pct=2.94%
```

## Estourar o limite

```bash
docker run --rm --memory=20m --memory-swap=20m alpine:3.19 \
  sh -c 'a=x; while true; do a="$a$a$a$a"; done'
echo $?   # 137
```

O container é encerrado pelo kernel (OOM killer) e sai com o código `137` (128 + sinal 9). Isso é o comportamento esperado: só ele cai, o servidor continua de pé.

## Alterar sem recriar

```bash
docker update --memory=128m --memory-swap=128m api
```

## Cuidados

- `--cpus` limita o **tempo de CPU**, e o processo fica mais lento. Já a memória **encerra** o processo. Dimensione a memória com folga.
- Em um Docker Desktop no Windows ou macOS, o limite vale dentro da VM do Docker, que tem a sua própria quota.
- Com `docker compose`, o equivalente fica em `deploy.resources.limits`.

Executado no Docker 29 (Docker Desktop, Windows), com `alpine:3.19`. O trecho do `docker compose` não foi executado.
