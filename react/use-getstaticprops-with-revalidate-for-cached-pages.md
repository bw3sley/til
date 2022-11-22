---
title: "Usar `getStaticProps` com `revalidate` para páginas em cache"
author: "bw3sley"
slug: "use-getstaticprops-with-revalidate-for-cached-pages"
tags:
  - nextjs
  - ssg
  - cache
created_at: "2022-11-22"

---

# Usar `getStaticProps` com `revalidate` para páginas em cache

Com `getStaticProps`, o Next.js gera o HTML **uma vez** e serve o mesmo arquivo para todo mundo, sem consultar o backend a cada acesso. O `revalidate` define de quantos em quantos segundos a página pode ser gerada de novo em segundo plano.

```tsx
// pages/products.tsx
import { GetStaticProps } from "next";

type Product = {
  id: number;
  name: string;
};

type ProductsProps = {
  products: Product[];
  generatedAt: string;
};

export default function Products({ products, generatedAt }: ProductsProps) {
  return (
    <main>
      <h1>Produtos</h1>
      <p>Página gerada em: {generatedAt}</p>

      <ul>
        {products.map((product) => (
          <li key={product.id}>{product.name}</li>
        ))}
      </ul>
    </main>
  );
}

export const getStaticProps: GetStaticProps<ProductsProps> = async () => {
  const response = await fetch("https://api.example.com/products");
  const products: Product[] = await response.json();

  return {
    props: {
      products,
      generatedAt: new Date().toLocaleTimeString("pt-BR"),
    },
    revalidate: 60 * 5, // gera a página de novo, no máximo, a cada 5 minutos
  };
};
```

Fluxo: o primeiro acesso serve a página em cache. Depois de 5 minutos, o próximo acesso ainda recebe a versão antiga, enquanto o Next.js gera uma nova. Os acessos seguintes já recebem a nova.

Use para conteúdo que muda pouco. Para dados que precisam estar sempre atualizados, o `getServerSideProps` é a opção correta.
