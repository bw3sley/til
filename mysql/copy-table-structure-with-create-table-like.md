---
title: "Copiar a estrutura de uma tabela com CREATE TABLE LIKE"
author: "bw3sley"
slug: "copy-table-structure-with-create-table-like"
tags:
  - mysql
  - sql
created_at: "2022-09-21"

---

# Copiar a estrutura de uma tabela com CREATE TABLE LIKE

No MySQL, `CREATE TABLE ... LIKE` cria uma tabela com base na definição de outra, sem copiar suas linhas.

```sql
CREATE TABLE orders_backup LIKE orders;
```
