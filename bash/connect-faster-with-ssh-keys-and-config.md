---
title: "Conectar mais rápido com chave SSH e arquivo config"
author: "bw3sley"
slug: "connect-faster-with-ssh-keys-and-config"
tags:
  - bash
  - ssh
created_at: "2022-10-12"

---

# Conectar mais rápido com chave SSH e arquivo config

Com uma chave SSH e o arquivo `~/.ssh/config`, a conexão deixa de pedir senha e o comando fica curto.

```bash
ssh-keygen -t ed25519 -C "ana@empresa.com"   # cria o par de chaves
ssh-copy-id usuario@servidor                 # instala a chave pública no servidor
```

```text
# ~/.ssh/config
Host producao
  HostName 203.0.113.10
  User deploy
  Port 2222
  IdentityFile ~/.ssh/id_ed25519
```

```bash
ssh producao             # no lugar de ssh -p 2222 deploy@203.0.113.10
scp app.zip producao:/tmp
```

O apelido definido em `Host` vale também para `scp`, `rsync` e `git`. A chave privada nunca deve sair da sua máquina, e só a `.pub` é copiada. O endereço do exemplo é de documentação, e o comando não foi executado.
