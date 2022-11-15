---
title: "Expor só alguns métodos com `forwardRef` e `useImperativeHandle`"
author: "bw3sley"
slug: "use-forwardref-and-useimperativehandle-to-expose-methods"
tags:
  - react
  - hooks
  - ref
created_at: "2022-11-15"

---

# Expor só alguns métodos com `forwardRef` e `useImperativeHandle`

Por padrão, passar um `ref` para um componente não funciona, e quando funciona expõe o nó inteiro do DOM. Com `forwardRef` o componente recebe o `ref` do pai, e com `useImperativeHandle` ele decide **quais métodos expor**, como `focus` e `clear`.

```tsx
import { forwardRef, useImperativeHandle, useRef } from "react";

export type SearchInputHandle = {
  focus: () => void;
  clear: () => void;
};

export const SearchInput = forwardRef<SearchInputHandle>(function SearchInput(_, ref) {
  const inputRef = useRef<HTMLInputElement>(null);

  useImperativeHandle(ref, () => ({
    focus() {
      inputRef.current?.focus();
    },
    clear() {
      if (inputRef.current) inputRef.current.value = "";
    },
  }));

  return <input ref={inputRef} placeholder="Buscar..." />;
});
```

```tsx
import { useRef } from "react";
import { SearchInput, SearchInputHandle } from "./SearchInput";

export function Toolbar() {
  const searchRef = useRef<SearchInputHandle>(null);

  return (
    <div>
      <SearchInput ref={searchRef} />

      <button onClick={() => searchRef.current?.focus()}>Focar</button>
      <button onClick={() => searchRef.current?.clear()}>Limpar</button>
    </div>
  );
}
```

O pai só consegue chamar `focus` e `clear`. Alterar o estilo do `input` pelo `ref` não é possível, porque o nó do DOM não é exposto.
