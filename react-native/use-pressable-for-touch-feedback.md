---
title: "Usar `Pressable` para dar feedback ao toque"
author: "bw3sley"
slug: "use-pressable-for-touch-feedback"
tags:
  - react-native
  - componentes
created_at: "2022-11-08"

---

# Usar `Pressable` para dar feedback ao toque

`Pressable` é o componente de toque mais flexível do React Native. Ele informa o estado `pressed` para você mudar o estilo enquanto o dedo está sobre ele, e aceita toque longo e área de toque ampliada.

```tsx
import { useState } from "react";
import { Pressable, StyleSheet, Text, View } from "react-native";

export function LikeButton() {
  const [likes, setLikes] = useState(0);

  return (
    <View style={styles.container}>
      <Pressable
        onPress={() => setLikes((current) => current + 1)}
        onLongPress={() => setLikes(0)}
        hitSlop={12}
        style={({ pressed }) => [styles.button, pressed && styles.buttonPressed]}
      >
        {({ pressed }) => (
          <Text style={styles.label}>
            {pressed ? "Segurando..." : "Curtir"}
          </Text>
        )}
      </Pressable>

      <Text>Curtidas: {likes}</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { padding: 24, gap: 12 },
  button: { backgroundColor: "#2563eb", padding: 14, borderRadius: 8 },
  buttonPressed: { opacity: 0.6 },
  label: { color: "#fff", textAlign: "center" },
});
```

- **`onPress`**: toque normal; **`onLongPress`**: toque longo (aqui, zera as curtidas).
- **`style` como função**: recebe `pressed` e permite mudar a aparência durante o toque.
- **`hitSlop`**: aumenta a área de toque além do tamanho visual do botão.
