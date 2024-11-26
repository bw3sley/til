---
title: "Reiniciar contêineres automaticamente com `--restart`"
author: "bw3sley"
slug: "restart-containers-automatically-with-restart-policy"
tags:
  - docker
  - restart
  - containers
created_at: "2024-11-26"

---

# Reiniciar contêineres automaticamente com `--restart`

A opção `--restart` diz ao Docker o que fazer quando o contêiner termina ou o servidor reinicia.

## Políticas

| Política | Comportamento |
|---|---|
| `no` | nunca reinicia (padrão) |
| `on-failure[:max]` | reinicia só se sair com código diferente de 0, com limite opcional |
| `always` | reinicia sempre; volta junto com o Docker |
| `unless-stopped` | como `always`, mas não volta se você o parou à mão |

## Exemplos

```bash
# serviço que deve ficar no ar
docker run -d --restart unless-stopped --name api minha-api

# tarefa que pode falhar, com até 2 tentativas
docker run -d --restart on-failure:2 --name job alpine:3.19 sh -c 'exit 1'
```

## Conferindo

```bash
docker inspect -f '{{.HostConfig.RestartPolicy.Name}} {{.HostConfig.RestartPolicy.MaximumRetryCount}} rc={{.RestartCount}} {{.State.Status}}' job
# on-failure 2 rc=2 exited
```

O contêiner `job` falhou, foi reiniciado 2 vezes (`rc=2`) e então ficou parado (`exited`), como combinado.

## Mudando depois de criado

```bash
docker update --restart no api
docker inspect -f '{{.HostConfig.RestartPolicy.Name}}' api
# no
```

## Qual escolher

- `unless-stopped` para serviços de longa duração, como APIs e bancos.
- `on-failure:N` para tarefas, para não ficar em loop infinito.
- `always` é parecido, mas reinicia mesmo o que você parou quando o Docker é reiniciado.

## Cuidado

Reiniciar não corrige a causa. Um contêiner que cai ao subir fica em ciclo de reinício, então olhe `docker logs` e combine com um `healthcheck`.

## Executado

Executado no Docker 29 com `alpine:3.19`: a política `on-failure:2` terminou em `rc=2` e `exited`, e o `docker update --restart no` mudou a política para `no`. O comportamento de `always` e `unless-stopped` após reiniciar o servidor segue a documentação e não foi executado.
