# bare-type-stripper

Heuristic lexer for stripping TypeScript type syntax to produce plain JavaScript. Stripped regions are replaced with spaces so source positions and line numbers are preserved.

## Usage

```js
const strip = require('bare-type-stripper')

strip(`
  const x: number = 1
  function f<T>(xs: T[]): T { return xs[0] }
`).toString()

// '
//   const x         = 1
//   function f   (xs   )    { return xs[0] }
// '
```

## API

See the [`bare-type-stripper` reference](https://docs.pears.com/reference/bare/modules/bare-type-stripper).

## What gets stripped

| Construct                 | Example                               |
| :------------------------ | :------------------------------------ |
| Type annotations          | `const x: number = 1`                 |
| Type aliases              | `type Foo = number`                   |
| Interfaces                | `interface Foo { x: number }`         |
| Type-only imports/exports | `import type { Foo } from 'mod'`      |
| Generics at declarations  | `function f<T>(x: T): T`              |
| Generics at call sites    | `foo<number>()`                       |
| Generic arrow functions   | `<T>(x: T) => x`                      |
| Type assertions           | `x as Foo`, `x satisfies Foo`         |
| Non-null assertion        | `obj!.foo`                            |
| Optional parameter marker | `function f(x?: T)`                   |
| Definite assignment       | `let x!: number`                      |
| Class member modifiers    | `public`, `private`, `readonly`, etc. |
| `implements` clauses      | `class C implements I`                |
| `declare` statements      | `declare const x: number`             |
| Overload signatures       | `function f(x: string): void`         |
| Abstract members          | `abstract foo(): void`                |

## What is left alone

- Decorators - they emit runtime code and are valid JavaScript syntax.

## What throws

Constructs with runtime semantics that a purely lexical stripper cannot reproduce are marked with the `ERROR` flag, and `strip()` throws a `SyntaxError` when it meets one:

- `enum` / `const enum` declarations - they emit a runtime object.
- `namespace` / `module` declarations with bodies - they emit runtime code.
- Parameter properties - `constructor(public x: number)` implies a `this.x = x` assignment that stripping the modifier would silently lose.
- Old-style angle-bracket type assertions (`<Foo>expr`) - indistinguishable from JSX. With `{ jsx: true }`, `<` where an expression starts is read as JSX instead, as TypeScript reads it in `.tsx` files, unless it opens the type parameters of a generic arrow function, written `<T,>` or `<T extends U>`.

## Limitations

The stripper targets `.ts` sources, and `.tsx` sources with `{ jsx: true }`. JSX is left as it is, for a later step to lower, and only the types in its expression containers and the type arguments of its tags are stripped.

## Threat model

`bare-type-stripper` is one of the addons Bare compiles into its binary, so it inherits [Bare's threat model](https://github.com/holepunchto/bare/blob/main/docs/threat-model.md). See [`docs/threat-model.md`](docs/threat-model.md) for where this addon sits in it.

## License

Apache-2.0
