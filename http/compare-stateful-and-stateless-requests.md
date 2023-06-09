---
title: "Diferenciar aplicações stateful e stateless"
author: "bw3sley"
slug: "compare-stateful-and-stateless-requests"
tags:
  - http
  - architecture
created_at: "2023-06-06"

---

# Diferenciar aplicações stateful e stateless

Em uma aplicação **stateful**, uma requisição pode depender de estado mantido pelo servidor entre requisições, como uma sessão em memória.

Em uma aplicação **stateless**, cada requisição contém as informações necessárias para ser processada, sem depender de uma sessão mantida na memória do servidor entre requisições. Isso não impede o uso de banco de dados para armazenar dados da aplicação.

**Exemplo stateful:** após o login, o servidor guarda a sessão em memória. Nas requisições seguintes, o cliente envia um identificador de sessão, e o servidor consulta essa sessão para reconhecer a pessoa.

**Exemplo stateless:** após o login, o cliente recebe um token assinado e o envia em cada requisição. O servidor valida o token em cada chamada para identificar a pessoa, sem precisar consultar uma sessão em memória.
