---
title: "Criar tipos novos com mapped types"
author: "bw3sley"
slug: "create-new-types-with-mapped-types"
tags:
  - typescript
  - tipos
created_at: "2022-11-29"

---

# Criar tipos novos com mapped types

Um *mapped type* percorre as chaves de um tipo e gera outro tipo a partir delas, com a sintaxe `[K in keyof T]`. Os utilitários `Partial`, `Readonly` e `Pick` são feitos assim.

```ts
type User = {
  id: number;
  name: string;
  email: string;
};

// todas as propriedades viram booleanas
type Flags<T> = {
  [K in keyof T]: boolean;
};

type UserFlags = Flags<User>;
// { id: boolean; name: boolean; email: boolean }

// todas as propriedades viram opcionais e somente leitura
type ReadonlyDraft<T> = {
  readonly [K in keyof T]?: T[K];
};

const draft: ReadonlyDraft<User> = { name: "Ana" };
// draft.name = "Bia"; // erro: propriedade somente leitura

// criar métodos a partir das chaves
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

type UserGetters = Getters<User>;
// { getId: () => number; getName: () => string; getEmail: () => string }

const getters: UserGetters = {
  getId: () => 1,
  getName: () => "Ana",
  getEmail: () => "ana@example.com",
};
```

- **`keyof T`:** a união das chaves de `T`.
- **`T[K]`:** o tipo do valor de cada chave.
- **`readonly` e `?`:** podem ser adicionados (ou removidos com `-readonly` e `-?`).
- **`as`:** renomeia as chaves geradas (disponível a partir do TypeScript 4.1).
