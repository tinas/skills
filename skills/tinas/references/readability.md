# Readability

How a file should read, whatever the language.

## Names

- A name says what the thing is or does, so nobody has to look at how it is used. `hasItems` could mean anything, `hasUnpaidOrders` cannot.
- Longer and clear beats short and vague. Avoid `data`, `info`, `helper`, `utils`, `common` and `base` as the whole name.
- Take the words from the people who do the work. If the shop says "preorder", the code says `preorder` and not `futureOrder`.
- One concept has one word, everywhere. If the API says `order`, no file calls it `purchase`. When a request uses another word than the code, keep the word of the code.
- A verb tells the truth. `getOrders` does not also save something.
- Match the siblings. Files next to each other share the same prefix, suffix and order of words.
- The folder already says it, so the file name does not repeat it.
- Rename when the meaning changes. An old name on new behaviour is worse than a bad name.

## Order in a file

A file reads from top to bottom like an article. Types and constants come first, then what the file exports, then the helpers. A function stands above the ones it calls.

```ts
export function summarizeOrder(order: Order): OrderSummary {
  const paidItems = order.items.filter(isPaid)
  return { count: paidItems.length, total: totalOf(paidItems) }
}

function isPaid(item: OrderItem): boolean {
  return item.status == ITEM_STATUS.paid
}

function totalOf(items: ReadonlyArray<OrderItem>): number {
  return items.reduce((total, item) => total + item.price, 0)
}
```

Helpers live at the top level of the file, not inside another function, so they can be read on their own. A composable or a factory may keep functions inside, because they share its state.

## Easy to trace

A reader can answer two questions about any value in half a minute. Where does it come from, and what can change it? If they cannot, there are too many layers or too many places that change it.

- Remove a layer that only passes things on.
- Prefer a returned value to a changed one, a local variable to a shared one, and a shared one to a global one.
- Every name has an import that shows where it comes from. A new project gets no auto-imports and no path aliases. An existing one keeps what it has.

## Steps and conditions

- Handle the empty or wrong case first and return early. The main path then needs no extra checks.
- Split a dense line into named steps. Chained ternaries and long one-liners hide the order of things.
- An object stays on one line while it is short and flat. When it holds another object, each property gets its own line. Lint usually accepts both, so the choice is yours.
- A condition only checks. When something also changes data, do it on its own line and name the result.

Here the reader has to take the line apart to see what is sent:

```ts
updateOrder({ customerId, orderId: id, changes: { isArchived: false } })
```

Here every value has its own place:

```ts
updateOrder({
  customerId,
  orderId: id,
  changes: { isArchived: false },
})
```

This line looks like a check, but it also adds a book to the cart:

```ts
if (!isInCart(book.id) && !(await addToCart(book.id))) return
```

Here the reader sees it:

```ts
if (!isInCart(book.id)) {
  const isAdded = await addToCart(book.id)
  if (!isAdded) return
}
```

## How much to split

Every new file is one more jump for the reader, so it has to give something back.

- Split a function or a component when the new name says more than the code it replaces, or when a part can change on its own.
- New code starts in the file that uses it. It gets its own file when a second file needs it, or when it is a topic that a person would look for by its name.
- That includes a constant, a type and a helper. A folder such as `constants/` is for what several files share, and having one does not mean that every constant goes there. A value used once goes inline, unless its name explains it.
- A long file is hard to read too. Cut it where one topic ends and the next begins, not into small pieces. Files that a reader always has to open together belong in one file.
- Code that does the same job in two places is shared, such as a request with its error message or the format of a price. Otherwise a fix reaches only one of them. Code that only looks alike may stay as it is.
- A few explicit pieces that look alike are better than one piece that a config object steers. The reader sees each case without running the config in their head.

## Comments

Before you write a comment, try to make it unnecessary with a rename, a split or a simpler shape. Most of the time that works.

Keep a comment when a careful person would otherwise "fix" the code and break it. Typical reasons are a browser or library bug, a rule from outside such as a bank or a backend, a security choice, data that people saved with an older version, or an order that must not change.

These are things you cannot change yourself. When the surprise is in your own code, change the code until it no longer surprises. The longer a comment has to defend the code below it, the more likely the code is wrong. When a test fails on the wrong edit, its name already gives the reason and the comment can go.

Write it for a person who sees the line for the first time.

- Say what goes wrong without this code, in plain words.
- One or two sentences.
- No file names or component names that will move, no internal jargon, no history.

Good, because it stops someone from removing the call:

```ts
// The bank rejects amounts with more than two decimals, even when they are zeros.
const amount = total.toFixed(2)
```

Not useful, because the code already says it:

```ts
// Format the total with two decimals
const amount = total.toFixed(2)
```

Not acceptable, because it talks about the change and gives orders to the next editor:

```ts
// Now uses toFixed instead of Math.round. Keep in sync with CheckoutSummary, do not change!
const amount = total.toFixed(2)
```

A `TODO` is fine when it says what will make it possible to remove the code.

A switched off lint rule or a `@ts-expect-error` is a comment too. Fix the cause first, above all when the rule finds real bugs. If the rule is wrong at this place, say why in one sentence.

## What to leave out

- Fallbacks for values that are always there, such as `?? ''` or `?? []`. They hide the real problem when the value is missing one day.
- Checks for states that the types or the caller already rule out.
- A magic value that stands for "nothing", such as `-1` or `'none'`. Use `undefined`.
- A guessed default. When the right value is not known, leave it `undefined` and say so, or fail clearly.
- Options, parameters and exports that nobody uses.
- Old code kept "just in case". Git has it.

When you replace something, remove all of it, including its types, styles, translations, exports and packages.
