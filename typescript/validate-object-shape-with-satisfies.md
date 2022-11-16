---
title: "Validar o formato de um objeto com `satisfies`"
author: "bw3sley"
slug: "validate-object-shape-with-satisfies"
tags:
  - typescript
  - tipos
created_at: "2022-11-16"

---

# Validar o formato de um objeto com `satisfies`

O operador `satisfies` (TypeScript 4.9) confere se um valor respeita um tipo **sem alargar o tipo inferido**. Com uma anotação (`: Tipo`), o TypeScript esquece os detalhes do valor; com `satisfies`, ele valida e mantém o tipo específico.

```ts
type Route = "home" | "profile" | "settings";

// Com anotação: valida, mas perde o tipo específico de cada valor
const annotatedPaths: Record<Route, string | string[]> = {
  home: "/",
  profile: "/profile/:id",
  settings: ["/settings", "/preferences"],
};

// annotatedPaths.home.toUpperCase();
// Erro: "home" pode ser string ou string[]

// Com satisfies: valida e mantém o tipo de cada propriedade
const paths = {
  home: "/",
  profile: "/profile/:id",
  settings: ["/settings", "/preferences"],
} satisfies Record<Route, string | string[]>;

paths.home.toUpperCase(); // ok, o TypeScript sabe que é string
paths.settings.map((path) => path.length); // ok, sabe que é string[]
```

O `satisfies` também pega erros de digitação e chaves que sobram ou faltam:

```ts
const brokenPaths = {
  home: "/",
  profil: "/profile/:id", // erro: "profil" não existe em Route
  settings: "/settings",
} satisfies Record<Route, string>;
```
