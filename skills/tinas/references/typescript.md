# TypeScript

Lint and the repo's guides win over this page. Do not start a second style in a repo that already has one.

## Style

| Write | Not | Because |
| --- | --- | --- |
| `Array<Order>` | `Order[]` | The reader sees "a list" first, and long item types stay readable |
| `function total() {}` | `const total = () => {}` | It has a name, it can sit below its caller, and it looks like a function |
| `interface Order {}` | `type Order = {}` | One way to describe an object. `type` is for unions and derived types |
| an `as const` object with a derived type | `enum` | Plain values that the code can use by name. For the states of one type, or an option that a caller passes in, written out literals are enough |
| `'asc' \| 'desc'` written out | a template literal type that builds them | The reader sees every option |
| `undefined` for "no value" | `null` | One empty value to think about. Use `null` where an API needs it |
| `==` and `!=` | `===` and `!==` | On equal types they do the same, and `== undefined` also covers `null`. Use `===` where lint asks for it, `Object.is` where identity matters |

PascalCase is for components, types, interfaces and classes. Fixed module constants are `UPPER_CASE`. Every other name is camelCase.

```ts
export const ORDER_STATUS = {
  open: 'open',
  paid: 'paid',
  shipped: 'shipped',
} as const

export type OrderStatus = (typeof ORDER_STATUS)[keyof typeof ORDER_STATUS]
```

## Types

- Let types flow from their source, such as a schema, a service function or a library. Do not write the same shape twice.
- `any`, a cast or a `!` usually means that the type is wrong somewhere earlier. Fix it there. An id that is a string in one place and a number in another is the same problem. Before you keep one, remove it and run the type check. If nothing fails, it was not needed.
- Data from outside is `unknown` until a schema has checked it. Use the schema library of the repo and derive the type from the schema.
- Make a wrong state impossible to write, as the [design reference](design.md) shows. A parameter that is always needed is required, and options that belong together are one object or one union member.
- A type guard checks everything its name claims. One that does not is worse than a cast, because the mistake hides behind a safe name.
- When code needs at least one item and writes `orders[0]!`, ask for `[Order, ...Order[]]` or return `undefined`. A list that may be empty stays a normal list.
- Use `satisfies` instead of a cast when you want the check and also the exact values.
- A type lives with the code that produces the value, in the same file, or in a `types.ts` next to it when several files need it. A `.d.ts` file only extends someone else's module, because `skipLibCheck` hides its errors.
- Avoid clever types. When a type takes longer to understand than the code it protects, use a simpler one.
- Name a type when it is used twice or when its name helps. Otherwise keep it inline.

## Functions

- Once the arguments stop being obvious at the call site, pass one object. `createOrder(book, 2, true, false)` tells the reader nothing.
- Exported functions of a package declare their return type. In an app, inference is fine, except around a [`switch` over kinds](#one-case-per-kind).
- Avoid boolean parameters that switch the behaviour. Two functions with clear names read better.
- Do not use overloads when a union or an optional parameter does the job.
- Data goes in and a result comes out. A function that changes its argument says so in its name, or better, does not do it.

## One case per kind

When a value differs per kind, use a complete `Record` instead of a chain of `if`s. Adding a kind then fails the type check until someone handles it.

```ts
const DELIVERY_DAYS: Record<DeliveryMethod, number> = {
  standard: 5,
  express: 2,
  pickup: 0,
}
```

Use it for plain values. In an app, an object whose values are functions is hard to follow, so prefer a `switch` or a few plain `if`s. A `switch` finds a missing kind too, but only when the function declares its return type and has no `default`. A package with many kinds may keep behaviour in a complete table when every entry does real work.

## Imports and exports

- Import only what you use, by name. Short imports stay on one line. Types come first, on their own `import type` lines.
- Relative imports have no extension, unless the repo does it differently.
- A module is a folder with an entry file, and only that file re-exports. Files inside the folder import each other directly.
- Two modules next to each other do not import from each other. Move the shared part to a place that both can use.
- `declare module` goes at the end of the file.
