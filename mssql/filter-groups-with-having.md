---
title: "Filtrar grupos com HAVING no SQL Server"
author: "bw3sley"
slug: "filter-groups-with-having"
tags:
  - sql-server
  - sql
created_at: "2022-09-20"

---

# Filtrar grupos com HAVING no SQL Server

`HAVING` filtra grupos produzidos por `GROUP BY`. No exemplo, apenas clientes com mais de um pedido aparecem no resultado.

```sql
SELECT CustomerID, COUNT(*) AS OrderCount
FROM Sales.SalesOrderHeader
GROUP BY CustomerID
HAVING COUNT(*) > 1;
```

A tabela usada no exemplo pertence ao banco de exemplo AdventureWorks.
