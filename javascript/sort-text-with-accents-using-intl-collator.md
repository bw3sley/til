---
title: "Ordenar textos com acentos usando `localeCompare` e `Intl.Collator`"
author: "bw3sley"
slug: "sort-text-with-accents-using-intl-collator"
tags:
  - javascript
  - intl
  - sorting
created_at: "2024-10-10"

---

# Ordenar textos com acentos usando `localeCompare` e `Intl.Collator`

O `sort()` sem argumentos compara os textos pelo código dos caracteres. Letras maiúsculas vêm antes das minúsculas e as acentuadas vão para o final. Para nomes de clientes, isso dá uma ordem estranha.

## O problema

```js
const nomes = ["Zé", "Ana", "Álvaro", "Bruno", "ana", "Érica", "abel"];

nomes.sort();
// [ 'Ana', 'Bruno', 'Zé', 'abel', 'ana', 'Álvaro', 'Érica' ]
```

O "Álvaro" e a "Érica" foram para o final, depois do "Zé".

## `localeCompare`

```js
nomes.sort((a, b) => a.localeCompare(b, "pt-BR"));
// [ 'abel', 'Álvaro', 'ana', 'Ana', 'Bruno', 'Érica', 'Zé' ]
```

Agora segue a ordem do alfabeto em português, ignorando a diferença entre maiúscula e acento na primeira comparação.

## `Intl.Collator`: criar uma vez, reusar

Em listas grandes, o `localeCompare` refaz a configuração a cada chamada. Um `Collator` é criado uma vez:

```js
const collator = new Intl.Collator("pt-BR");
nomes.sort(collator.compare);
```

## Números dentro do texto: `numeric`

```js
const itens = ["Item 10", "Item 2", "Item 1"];

itens.sort();
// [ 'Item 1', 'Item 10', 'Item 2' ]

itens.sort(new Intl.Collator("pt-BR", { numeric: true }).compare);
// [ 'Item 1', 'Item 2', 'Item 10' ]
```

## Ignorar acento ou maiúscula: `sensitivity`

```js
"a".localeCompare("A", "pt-BR");                          // -1
"a".localeCompare("A", "pt-BR", { sensitivity: "base" });   // 0  (ignora a caixa)
"a".localeCompare("á", "pt-BR", { sensitivity: "base" });   // 0  (ignora o acento)
"a".localeCompare("á", "pt-BR", { sensitivity: "accent" }); // -1 (considera o acento)

new Intl.Collator("pt-BR", { sensitivity: "base" }).compare("Jose", "José"); // 0
```

Útil para busca ("jose" encontra "José") e para remover duplicados.

## Cuidados

- A ordem depende do idioma: `["z", "ä", "a"]` fica `a, ä, z` em alemão (`"de"`) e `a, z, ä` em sueco (`"sv"`).
- Informe sempre o idioma. Sem ele, vale o idioma do ambiente, e o resultado pode mudar de uma máquina para outra.
- Para ordenar no banco de dados, o que manda é o *collation* da coluna, e não o JavaScript.

Executado no Node 26 (que inclui os dados de idioma completos). Navegadores e versões do Node sem eles podem ordenar diferente.
