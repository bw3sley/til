---
title: "Registrar eventos com o módulo `logging`"
author: "bw3sley"
slug: "log-events-with-the-logging-module"
tags:
  - python
  - logging
created_at: "2024-11-21"

---

# Registrar eventos com o módulo `logging`

O módulo `logging` substitui os `print` de depuração por mensagens com nível, horário e origem, que você liga e desliga sem mexer no código.

## Configuração básica

```python
import logging, sys

logging.basicConfig(
    level=logging.INFO,
    format="%(asctime)s %(levelname)s %(name)s: %(message)s",
    datefmt="%H:%M:%S",
    stream=sys.stdout,
)

log = logging.getLogger("pedidos")

log.debug("não aparece")                       # DEBUG < INFO
log.info("pedido %s criado, total=%.2f", 42, 120.5)
log.warning("estoque baixo: %s", "A1")
log.error("erro simples")
```

Saída:

```text
22:34:32 INFO pedidos: pedido 42 criado, total=120.50
22:34:32 WARNING pedidos: estoque baixo: A1
22:34:32 ERROR pedidos: erro simples
```

## Níveis

Do menor ao maior: `DEBUG` (10), `INFO` (20), `WARNING` (30), `ERROR` (40), `CRITICAL` (50). O `level` da configuração esconde tudo o que estiver abaixo dele. O padrão é `WARNING`.

## Erros com traceback

```python
try:
    1 / 0
except ZeroDivisionError:
    log.exception("falha ao calcular desconto")
```

O `log.exception` usa o nível `ERROR` e já inclui o traceback completo. Só funciona dentro do `except`.

## Passe os argumentos, não a string pronta

```python
log.info("pedido %s criado", pedido_id)   # bom: só monta o texto se o nível estiver ativo
log.info(f"pedido {pedido_id} criado")    # monta sempre
```

## Um logger por módulo

```python
log = logging.getLogger(__name__)
```

Os nomes com ponto formam uma hierarquia: `pedidos.pagamento` herda a configuração de `pedidos`. Em um módulo de biblioteca, só crie o logger e deixe a configuração para a aplicação.

## Executado

Executado no Python 3.12: a saída acima, o filtro do `DEBUG`, o traceback do `log.exception` e a herança de configuração por um logger filho (`pedidos.pagamento`).
