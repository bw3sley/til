---
title: "Editar texto na linha de comando com `sed`"
author: "bw3sley"
slug: "edit-text-with-sed"
tags:
  - bash
  - sed
  - text-processing
created_at: "2024-08-22"

---

# Editar texto na linha de comando com `sed`

O `sed` lê um texto, aplica comandos e escreve o resultado. É a ferramenta para trocar, apagar ou filtrar linhas sem abrir um editor.

Os exemplos usam este `pedidos.csv`:

```csv
id;cliente;status;total
1;Ana;pago;120,50
2;Bruno;pendente;80,00
3;Carla;pago;300,00
# comentario
4;Ana;cancelado;45,00
```

## Substituir (`s`)

```bash
sed 's/pago/PAGO/' pedidos.csv
```

Sem a flag `g`, troca só a **primeira** ocorrência de cada linha:

```bash
echo "pago pago" | sed 's/pago/ok/'    # ok pago
echo "pago pago" | sed 's/pago/ok/g'   # ok ok
```

## Apagar linhas (`d`)

```bash
sed '/^#/d' pedidos.csv    # remove comentários (sobram 5 linhas)
sed '1d' pedidos.csv       # remove o cabeçalho
```

## Mostrar só o que interessa (`-n` e `p`)

```bash
sed -n '/Ana/p' pedidos.csv   # só as linhas da Ana
sed -n '2,3p' pedidos.csv     # só as linhas 2 e 3
```

## Regex estendida e referência (`-E`)

Trocar a vírgula decimal por ponto, só nas linhas de dados:

```bash
sed -E '/^[0-9]/ s/([0-9]+),([0-9]+)$/\1.\2/' pedidos.csv
# 2;Bruno;pendente;80.00
```

O `\1` e o `\2` repetem o que os parênteses capturaram. O `&` repete tudo que casou:

```bash
echo "total 120" | sed 's/[0-9]\+/R$ &/'   # total R$ 120
```

## Outro delimitador

Com barras no texto, troque o `/` por outro símbolo:

```bash
echo "/var/www/loja" | sed 's|/var/www|/srv|'   # /srv/loja
```

## Editar o arquivo no lugar (`-i`)

```bash
sed -i 's/;/,/g' pedidos.csv            # altera o arquivo
sed -i.bak 's/Ana/Ana Souza/' pedidos.csv   # altera e guarda pedidos.csv.bak
```

## Cuidados

- `-i` **sobrescreve** o arquivo. Use `-i.bak` ou teste antes sem a opção.
- No `sed` do macOS (BSD), `-i` exige um argumento: `sed -i '' ...`. Estes exemplos são do GNU `sed` (Linux e Git Bash).
- `sed` não entende CSV: uma vírgula dentro de aspas será trocada também.
- Para remover o `\r` de arquivos do Windows: `sed 's/\r$//'`.

Executado no GNU sed 4.9 (Git Bash).
