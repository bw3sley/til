---
title: "Guardar e ver a saída ao mesmo tempo com `tee`"
author: "bw3sley"
slug: "save-and-view-output-with-tee"
tags:
  - bash
  - pipes
  - logs
created_at: "2024-05-09"

---

# Guardar e ver a saída ao mesmo tempo com `tee`

O `tee` lê a entrada e a copia para um arquivo **e** para a saída padrão. É um "T" no cano: o texto segue adiante e também fica salvo.

## Uso básico

```bash
cat entrada.txt | tee saida.log | grep erro
# erro pedido 2

cat saida.log
# ok pedido 1
# erro pedido 2
# ok pedido 3
```

O `grep` mostrou só a linha de erro, mas o arquivo guardou tudo.

## Acrescentar em vez de sobrescrever

Por padrão, o `tee` apaga o arquivo antes de escrever. Com `-a` ele acrescenta ao final:

```bash
echo "linha extra" | tee -a saida.log > /dev/null
wc -l < saida.log
# 4
```

## Vários arquivos

```bash
echo "x" | tee a.log b.log > /dev/null
ls a.log b.log
# a.log  b.log
```

## Guardar log de um script

```bash
./migrar.sh 2>&1 | tee migracao.log
```

O `2>&1` junta os erros com a saída normal. Assim o `migracao.log` guarda tudo e você acompanha na tela.

## Escrever em arquivo que precisa de `sudo`

Este é o uso clássico. O redirecionamento `>` é feito pelo seu shell, e não pelo `sudo`, então falha:

```bash
sudo echo "127.0.0.1 loja.local" >> /etc/hosts   # Permission denied
```

Com `tee`, quem abre o arquivo é o processo com `sudo`:

```bash
echo "127.0.0.1 loja.local" | sudo tee -a /etc/hosts
```

## Cuidado com o código de saída

O código de saída de um pipe é o do **último** comando. Se o primeiro falhar, o `tee` termina com sucesso e o erro passa despercebido:

```bash
false | tee t.log
echo "${PIPESTATUS[0]} ${PIPESTATUS[1]}"
# 1 0
```

`PIPESTATUS` mostra o código de cada etapa. Para o pipe inteiro falhar quando qualquer parte falhar, use `set -o pipefail`:

```bash
set -o pipefail
false | tee /dev/null
echo $?
# 1
```

Executado no Git Bash. O exemplo com `sudo` é ilustrativo (precisa de Linux e permissão de administrador) e não foi executado.
