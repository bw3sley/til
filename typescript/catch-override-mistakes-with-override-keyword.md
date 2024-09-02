---
title: "Evitar erros de herança com a palavra-chave `override`"
author: "bw3sley"
slug: "catch-override-mistakes-with-override-keyword"
tags:
  - typescript
  - classes
  - inheritance
created_at: "2024-09-03"

---

# Evitar erros de herança com a palavra-chave `override`

Quando uma classe filha redefine um método da classe pai, o TypeScript não avisa se você errou o nome do método. O método novo vira apenas mais um método, e o do pai continua sendo usado. A palavra-chave `override` transforma esse erro em erro de compilação.

## Exemplo

```ts
class Base {
  calcular(total: number) { return total; }
}

class Ok extends Base {
  override calcular(total: number) { return total * 0.9; }
}

class Erro extends Base {
  override calcul(total: number) { return total; }
}
```

O compilador (tsc 7.1.2, com `--strict`) reclama da classe `Erro`:

```
error TS4117: This member cannot have an 'override' modifier because it is not
declared in the base class 'Base'. Did you mean 'calcular'?
```

Sem o `override`, o `calcul` passaria como um método novo, e `calcular` continuaria com o comportamento do pai.

## Obrigar o uso: `noImplicitOverride`

No `tsconfig.json`:

```json
{ "compilerOptions": { "noImplicitOverride": true } }
```

Com a opção ligada, **esquecer** o `override` também vira erro:

```ts
class Sem extends Base {
  calcular(total: number) { return total; }
}
// error TS4114: This member must have an 'override' modifier because it
// overrides a member in the base class 'Base'.
```

Assim, se alguém renomear ou remover o método na classe pai, as filhas deixam de compilar e você descobre o problema na hora.

## Cuidados

- `override` só existe no TypeScript. No JavaScript puro, nada o protege.
- Ele só vale para classes com `extends`.
- O decorador `@override` do Python (`typing.override`) tem a mesma ideia, mas lá a verificação fica por conta de um verificador de tipos externo.

Executado com o `tsc` 7.1.2, nas duas configurações.
