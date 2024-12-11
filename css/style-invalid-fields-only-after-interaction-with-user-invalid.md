---
title: "Estilizar campos inválidos só depois da interação com `:user-invalid`"
author: "bw3sley"
slug: "style-invalid-fields-only-after-interaction-with-user-invalid"
tags:
  - css
  - formularios
  - seletores
created_at: "2024-12-11"

---

# Estilizar campos inválidos só depois da interação com `:user-invalid`

O `:invalid` marca um campo inválido **desde o primeiro instante**, então um formulário recém-aberto já aparece todo vermelho. O `:user-invalid` só vale depois que a pessoa interagiu com o campo.

## O problema

```css
input:invalid {
  border-color: red;   /* já vermelho antes de digitar */
}
```

## A solução

```css
input:user-invalid {
  border-color: red;
}

input:user-valid {
  border-color: green;
}
```

```html
<form>
  <label>E-mail <input type="email" name="email" required></label>
  <label>Quantidade <input type="number" name="qtd" min="1" required></label>
  <button>Enviar pedido</button>
</form>
```

O campo só fica vermelho depois que a pessoa sai dele (perde o foco) ou tenta enviar o formulário.

## Como o navegador decide

Em geral, o estado "de usuário" começa quando o campo perde o foco depois de editado, ou quando o formulário é enviado. Os detalhes variam um pouco entre navegadores.

## Dica de acessibilidade

Não dependa só da cor. Mostre também uma mensagem de texto:

```css
input:user-invalid + .erro {
  display: block;
}
```

## Alternativa antiga

Antes, usava-se uma classe adicionada com JavaScript no evento `blur`, ou a combinação `:not(:placeholder-shown):invalid`, que é frágil.

## Suporte

Segundo o `@mdn/browser-compat-data`: Chrome 119, Firefox 88 e Safari 16.5.

Não executado: o efeito depende da interação em um navegador. Os trechos seguem a documentação do MDN.
