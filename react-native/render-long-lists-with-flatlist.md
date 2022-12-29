---
title: "Renderizar listas longas com FlatList"
author: "bw3sley"
slug: "render-long-lists-with-flatlist"
tags:
  - react-native
  - list
created_at: "2022-12-29"

---

# Renderizar listas longas com FlatList

`FlatList` renderiza apenas os itens visíveis na tela, o que a torna mais leve que usar `map` dentro de um `ScrollView`.

```tsx
import { FlatList, Text, View } from "react-native";

type Order = { id: string; customer: string; total: number };

const orders: Order[] = [
  { id: "1", customer: "Ana", total: 50 },
  { id: "2", customer: "Bruno", total: 30 },
  { id: "3", customer: "Carla", total: 80 },
];

export function OrderList() {
  return (
    <FlatList
      data={orders}
      keyExtractor={(order) => order.id}
      renderItem={({ item }) => (
        <View>
          <Text>{item.customer}</Text>
          <Text>R$ {item.total}</Text>
        </View>
      )}
      ListEmptyComponent={<Text>Nenhum pedido</Text>}
    />
  );
}
```

- `data` recebe a lista e `renderItem` define como cada item é desenhado.
- `keyExtractor` precisa devolver uma chave única e estável por item.
- `ListEmptyComponent` aparece quando a lista está vazia.
