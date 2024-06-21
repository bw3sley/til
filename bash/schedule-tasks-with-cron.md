---
title: "Agendar tarefas com `cron`"
author: "bw3sley"
slug: "schedule-tasks-with-cron"
tags:
  - bash
  - cron
  - automation
created_at: "2024-06-18"

---

# Agendar tarefas com `cron`

O `cron` executa comandos em horários marcados. Você descreve o horário em um arquivo chamado *crontab*, e o serviço `crond` cuida do resto.

## A sintaxe

```text
┌───────── minuto (0-59)
│ ┌─────── hora (0-23)
│ │ ┌───── dia do mês (1-31)
│ │ │ ┌─── mês (1-12)
│ │ │ │ ┌─ dia da semana (0-7; 0 e 7 = domingo)
│ │ │ │ │
* * * * *  comando
```

## Exemplos

```text
0 3 * * *      /opt/loja/backup.sh          # todo dia às 03:00
*/15 * * * *   /opt/loja/sincroniza.sh      # a cada 15 minutos
30 8 * * 1-5   /opt/loja/relatorio.sh       # 08:30, de segunda a sexta
0 0 1 * *      /opt/loja/fechamento.sh      # dia 1º de cada mês, à meia-noite
@reboot        /opt/loja/inicia.sh          # ao ligar a máquina
```

- `*` significa "todos os valores".
- `*/15` significa "a cada 15".
- `1-5` é um intervalo e `1,15` uma lista.

## Editar e listar

```bash
crontab -e   # abre o seu crontab no editor
crontab -l   # lista as tarefas
crontab -r   # apaga TODAS as tarefas (sem confirmar)
```

## Teste real

Em um container Alpine, com a tarefa:

```bash
* * * * * echo "rodou $(date +%H:%M:%S)" >> /tmp/saida.log 2>&1
```

Depois de dois minutos, o log tinha:

```text
rodou 00:28:00
rodou 00:29:00
```

A execução acontece sempre no segundo `:00` do minuto.

## Por que o script "funciona na mão e não no cron"

O `cron` roda com um ambiente mínimo: quase sem variáveis e com um `PATH` curto. As causas mais comuns:

- Use **caminhos completos** para comandos e arquivos (`/usr/bin/python3`, `/opt/loja/dados.csv`).
- Defina o `PATH` no topo do crontab:

```text
PATH=/usr/local/bin:/usr/bin:/bin
```

- O diretório atual **não** é o seu. Use `cd /opt/loja && ./relatorio.sh`.

## Guardar a saída

Sem redirecionamento, a saída é enviada por e-mail ao usuário (ou perdida). Registre em arquivo:

```text
0 3 * * * /opt/loja/backup.sh >> /var/log/backup.log 2>&1
```

## Cuidado: `%`

No crontab, o `%` tem significado especial (vira quebra de linha). Escape com `\%`:

```text
0 3 * * * tar czf /backup/loja-$(date +\%F).tgz /opt/loja
```

## Cuidados

- O `cron` usa o fuso horário do servidor. Confira com `date`.
- Se a máquina estiver desligada no horário, a tarefa **não** roda depois. Para isso existe o `anacron`.
- Evite tarefas que demoram mais do que o intervalo, senão duas execuções se sobrepõem. O `flock` ajuda a impedir isso.

Executado no Alpine (`crond` do BusyBox, que usa a mesma sintaxe). O exemplo de `tar` e o comportamento de `anacron` não foram executados.
