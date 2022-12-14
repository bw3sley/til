---
title: "Ajustar altura em telas móveis com dvh"
author: "bw3sley"
slug: "size-full-screen-areas-on-mobile-with-dvh"
tags:
  - css
  - units
created_at: "2022-12-14"

---

# Ajustar altura em telas móveis com dvh

No celular, `100vh` considera a tela sem a barra do navegador, e o conteúdo fica cortado quando a barra aparece. As unidades dinâmicas `dvh`, `svh` e `lvh` corrigem isso. Chegaram ao Chrome 108, em novembro de 2022.

```css
.hero {
  min-height: 100vh;   /* fallback para navegadores antigos */
  min-height: 100dvh;  /* acompanha a barra aparecendo e sumindo */
}
```

- `svh` (small): altura com a barra visível. Sempre cabe na tela.
- `lvh` (large): altura com a barra escondida.
- `dvh` (dynamic): muda conforme a barra aparece ou some.

Repetir a propriedade com `vh` antes garante um valor para quem não tem suporte, pois o navegador ignora a declaração que não entende. Não executado, pois depende do navegador.
