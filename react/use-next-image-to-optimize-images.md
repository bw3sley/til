---
title: "Usar `next/image` para otimizar imagens automaticamente"
author: "bw3sley"
slug: "use-next-image-to-optimize-images"
tags:
  - nextjs
  - imagem
  - performance
created_at: "2022-11-23"

---

# Usar `next/image` para otimizar imagens automaticamente

O componente `Image` do Next.js redimensiona e converte a imagem para formatos mais leves, e só carrega as que aparecem na tela (*lazy loading*). Ele também reserva o espaço da imagem, o que evita que o layout "pule" quando ela carrega.

```tsx
import Image from "next/image";
import logo from "../public/logo.png"; // importar já informa largura e altura

export default function Home() {
  return (
    <main>
      {/* imagem importada: width e height são descobertos automaticamente */}
      <Image src={logo} alt="Logo da empresa" priority />

      {/* imagem remota: width e height são obrigatórios */}
      <Image
        src="https://example.com/banner.jpg"
        alt="Banner da campanha"
        width={800}
        height={400}
      />
    </main>
  );
}
```

- **`priority`**: carrega a imagem logo, indicado para a que aparece no topo da página (sem lazy loading).
- **`width` e `height`**: reservam o espaço da imagem.
- **`alt`**: obrigatório, para acessibilidade.

Para imagens de domínios externos, é preciso liberar o domínio em `next.config.js`:

```js
// next.config.js
module.exports = {
  images: {
    domains: ["example.com"],
  },
};
```
