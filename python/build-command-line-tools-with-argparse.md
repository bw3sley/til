---
title: "Criar ferramentas de linha de comando com `argparse`"
author: "bw3sley"
slug: "build-command-line-tools-with-argparse"
tags:
  - python
  - cli
  - argparse
created_at: "2024-11-07"

---

# Criar ferramentas de linha de comando com `argparse`

O módulo `argparse`, da biblioteca padrão, lê argumentos do terminal, converte os tipos, valida as opções e gera a mensagem de ajuda sozinho.

## Exemplo: filtrar um arquivo de pedidos

```python
import argparse

parser = argparse.ArgumentParser(description="Lista pedidos de um CSV")
parser.add_argument("arquivo")                                   # obrigatório
parser.add_argument("-s", "--status", choices=["pago", "pendente", "cancelado"])
parser.add_argument("-n", "--limite", type=int, default=10)
parser.add_argument("-f", "--formato", default="tabela")
parser.add_argument("-v", "--verbose", action="store_true")

args = parser.parse_args()
print(args.arquivo, args.status, args.limite, args.verbose)
```

```bash
python pedidos.py pedidos.csv -s pendente -n 5 -v
```

Resultado:

```python
Namespace(arquivo='pedidos.csv', status='pendente', limite=5, verbose=True, formato='tabela')
```

## O que ele faz por você

- `type=int` converte o texto em número.
- `choices` rejeita valores fora da lista.
- `default` define o valor quando a opção não vem.
- `action="store_true"` cria uma opção que liga um `True`, sem valor.
- `-h` e `--help` geram a ajuda automaticamente.

## Erros claros

Um valor inválido encerra o programa com código de saída `2` e uma mensagem:

```text
argument -n/--limite: invalid int value: 'abc'
argument -s/--status: invalid choice: 'outro' (choose from pago, pendente, cancelado)
the following arguments are required: arquivo
```

## Testando sem o terminal

`parse_args` aceita uma lista, o que facilita os testes:

```python
args = parser.parse_args(["pedidos.csv", "-n", "3"])
assert args.limite == 3
```

## Executado

Executado no Python 3.12: o resultado do `Namespace` e os três erros acima, com código de saída 2. A mensagem de ajuda (`-h`) foi gerada, mas não está copiada aqui.
