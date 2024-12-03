---
title: "Entender o Model Context Protocol (MCP)"
author: "bw3sley"
slug: "understand-model-context-protocol-mcp"
tags:
  - ai
  - mcp
  - ferramentas
created_at: "2024-12-03"

---

# Entender o Model Context Protocol (MCP)

O MCP (*Model Context Protocol*) é um **protocolo aberto**, anunciado pela Anthropic em novembro de 2024, que padroniza como aplicações de IA se conectam a ferramentas e dados externos. Em vez de uma integração diferente para cada serviço, qualquer cliente MCP fala com qualquer servidor MCP.

Os três papéis:

- **Host:** o aplicativo de IA usado pela pessoa (um editor, um chat).
- **Cliente:** a parte do host que mantém a conexão com um servidor.
- **Servidor:** o programa que expõe **tools** (ações), **resources** (dados) e **prompts** (modelos de instrução).

A comunicação usa mensagens JSON-RPC 2.0. O cliente primeiro descobre as ferramentas do servidor:

```json
{ "jsonrpc": "2.0", "id": 1, "method": "tools/list" }
```

Resposta do servidor, descrevendo uma ferramenta (exemplo ilustrativo):

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "tools": [
      {
        "name": "get_order_status",
        "description": "Consulta o status de um pedido pelo número",
        "inputSchema": {
          "type": "object",
          "properties": {
            "orderId": { "type": "string" }
          },
          "required": ["orderId"]
        }
      }
    ]
  }
}
```

Quando o modelo decide usar a ferramenta, o cliente a chama:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "get_order_status",
    "arguments": { "orderId": "A-1042" }
  }
}
```

E o servidor responde com o resultado:

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "content": [{ "type": "text", "text": "Pedido A-1042: enviado" }]
  }
}
```

Quem constrói o servidor descreve a ferramenta uma vez, e qualquer aplicação compatível com MCP consegue usá-la.
