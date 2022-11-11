---
title: "Espaçar itens do Flexbox com `gap`"
author: "bw3sley"
slug: "use-gap-to-space-flex-items"
tags:
  - css
  - flexbox
  - layout
created_at: "2022-11-10"

---

# Espaçar itens do Flexbox com `gap`

`gap` define o espaço **entre** os itens de um container flex (ou grid), sem precisar de margens nos filhos. O navegador não adiciona espaço antes do primeiro nem depois do último item.

```html
<ul class="tags">
  <li>HTML</li>
  <li>CSS</li>
  <li>JavaScript</li>
  <li>TypeScript</li>
  <li>React</li>
</ul>
```

```css
/* com margens: precisa de hacks para o último item */
.tags-old {
  display: flex;
}

.tags-old li {
  margin-right: 8px;
}

.tags-old li:last-child {
  margin-right: 0;
}

/* com gap: uma linha resolve */
.tags {
  display: flex;
  flex-wrap: wrap;
  gap: 8px 12px; /* linha | coluna */
  padding: 0;
  list-style: none;
}

.tags li {
  padding: 4px 10px;
  background: #e5e7eb;
  border-radius: 999px;
}
```

- `gap: 8px` aplica o mesmo espaço nas duas direções.
- `gap: 8px 12px` usa 8px entre linhas e 12px entre colunas (`row-gap` e `column-gap`).
- Com `flex-wrap: wrap`, o espaço vertical também aparece entre as linhas quebradas, sem margens extras.
