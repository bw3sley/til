---
title: "Guardar dados privados com WeakMap"
author: "bw3sley"
slug: "keep-private-data-with-weakmap"
tags:
  - javascript
  - memory
created_at: "2022-05-24"

---

# Guardar dados privados com WeakMap

`WeakMap` associa dados a objetos usados como chave, sem impedir que esses objetos sejam coletados pelo garbage collector. Quando o objeto some, a entrada some junto.

```js
const privateData = new WeakMap();

class Account {
  constructor(balance) {
    privateData.set(this, { balance });
  }

  get balance() {
    return privateData.get(this).balance;
  }
}

const account = new Account(50);

account.balance;         // 50
Object.keys(account);    // [] (nada exposto)
```

As chaves de um `WeakMap` precisam ser objetos, e ele não tem `size` nem permite iterar. Isso é proposital, porque o conteúdo pode mudar a qualquer momento com a coleta de lixo.

É útil para guardar metadados de elementos DOM ou de objetos externos sem criar vazamentos de memória. Hoje, campos privados com `#` cobrem o caso dos dados privados de classes.
