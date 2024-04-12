---
title: "Achar todas as ocorrências com `matchAll` e grupos nomeados"
author: "bw3sley"
slug: "find-all-matches-with-matchall-and-named-groups"
tags:
  - javascript
  - regex
  - string
created_at: "2024-04-11"

---

# Achar todas as ocorrências com `matchAll` e grupos nomeados

`String.prototype.match` com a flag `g` devolve só os textos encontrados, sem os grupos. `matchAll` devolve cada ocorrência completa, com posição e grupos.

## Grupos nomeados

Dê um nome ao grupo com `(?<nome>...)`. O resultado fica em `match.groups`:

```js
const texto = "Pedido 2024-03-15 total 120, pedido 2024-04-02 total 80";
const data = /(?<ano>\d{4})-(?<mes>\d{2})-(?<dia>\d{2})/g;

for (const m of texto.matchAll(data)) {
  console.log(m.index, m[0], m.groups);
}
// 7  2024-03-15 { ano: '2024', mes: '03', dia: '15' }
// 36 2024-04-02 { ano: '2024', mes: '04', dia: '02' }
```

Cada `m` é igual ao resultado de `exec`: `m[0]` é o texto todo, `m.index` é a posição e `m.groups` tem os grupos pelo nome.

## Por que não `match` com `g`

```js
texto.match(data);
// [ '2024-03-15', '2024-04-02' ]
```

Com `g`, o `match` só devolve os textos. Perde a posição e os grupos.

## `matchAll` devolve um iterador

Para ter um array, use o spread:

```js
const achados = [...texto.matchAll(data)];
achados.length; // 2
```

## A flag `g` é obrigatória

```js
texto.matchAll(/\d+/);
// TypeError: String.prototype.matchAll called with a non-global RegExp argument
```

## Usar o nome do grupo no `replace`

Nos textos de substituição, `$<nome>` insere o grupo:

```js
"2024-03-15".replace(
  /(?<ano>\d{4})-(?<mes>\d{2})-(?<dia>\d{2})/,
  "$<dia>/$<mes>/$<ano>"
);
// "15/03/2024"
```

## Alternativa antiga: `exec` em loop

Antes do `matchAll`, era preciso chamar `exec` várias vezes. A regex com `g` guarda a posição em `lastIndex`, e esse estado pode causar bugs ao reutilizar a mesma regex:

```js
const r = /(\d+)/g;
r.exec("a1b2")?.[0]; // "1"  (lastIndex agora é 2)
r.exec("a1b2")?.[0]; // "2"
```

O `matchAll` copia a regex por dentro, então o `lastIndex` da sua regex não é alterado.

Executado no Node 26.
