---
title: "Copiar e colar texto com `navigator.clipboard`"
author: "bw3sley"
slug: "copy-and-paste-text-with-navigator-clipboard"
tags:
  - javascript
  - clipboard
  - browser
created_at: "2024-12-16"

---

# Copiar e colar texto com `navigator.clipboard`

A API `navigator.clipboard` lê e escreve na área de transferência com `Promise`, no lugar do antigo `document.execCommand("copy")`.

## Copiando

```js
const botao = document.querySelector("#copiar");

botao.addEventListener("click", async () => {
  try {
    await navigator.clipboard.writeText("PED-2024-0042");
    botao.textContent = "Copiado!";
  } catch (erro) {
    botao.textContent = "Não foi possível copiar";
  }
});
```

## Colando

```js
const texto = await navigator.clipboard.readText();
```

A leitura é mais protegida: o navegador **pede permissão** à pessoa.

## Regras

- Funciona só em contexto seguro (**HTTPS** ou `localhost`).
- A escrita normalmente exige um gesto do usuário, como um clique. Chamar do nada pode ser negado.
- Use sempre `try/catch`: a promessa é rejeitada se a permissão for negada.
- Em um `iframe`, a permissão precisa ser liberada pelo atributo `allow`.

## Exemplo: botão de copiar código de rastreio

```js
async function copiarRastreio(codigo) {
  if (!navigator.clipboard) return false;   // navegador sem suporte
  try {
    await navigator.clipboard.writeText(codigo);
    return true;
  } catch {
    return false;
  }
}
```

## Suporte

Segundo o `@mdn/browser-compat-data`:

| Método | Chrome | Firefox | Safari |
|---|---|---|---|
| `writeText` | 66 | 63 | 13.1 |
| `readText` | 66 | 125 | 13.1 |

No Firefox, a escrita também depende de um gesto do usuário.

Não executado: a API depende de um navegador, de HTTPS e de permissão. Os trechos seguem a documentação do MDN.
