# Design

How to shape code before you write it and while it grows.

## Start with the data

Decide what the data looks like before you write the logic. With the right shape, most conditions disappear.

This payment can be paid and failed at the same time, and nothing stops it:

```ts
interface Payment {
  isPending: boolean
  isPaid: boolean
  paidAt?: Date
  errorMessage?: string
}
```

Here a payment is in exactly one state, and each state has only what belongs to it:

```ts
type Payment =
  | { status: 'pending' }
  | { status: 'paid'; paidAt: Date }
  | { status: 'failed'; errorMessage: string }
```

What every state has goes in front, as in `{ id: number } & (…)`.

Sometimes other fields make the mistake impossible. A sale with a start and an end can end before it starts, so every form has to check it. A sale with a start and a number of days cannot.

These are signs that the shape is missing:

- a second boolean that has to change together with the first
- a chain of `if`s that gets one more branch with every feature
- the same check in several files
- the same three values that always travel together
- a small change that needs edits in many files

Keep plain code when it is clear, stays in one place and will not grow. A structure that removes no branch and no wrong state is only one more thing to read.

## One owner for every fact

A fact is stored in one place. What follows from it is calculated and not stored a second time. A cart that keeps its books and also its discount needs every function to update both. One day `removeBook` clears the discount although enough books are left.

Two things that only look the same are two facts. A price on a receipt is for people, and a price in a file is read again by a program. When both come from one function, a nicer receipt breaks the file.

Before two parts share something that both can change, ask whether they need to. Often each can have its own, and the results only meet where they are read.

## A lot of work behind a small door

A good module takes a lot of work off its caller and asks for little. Everything the caller has to know is the price, and that includes the order of the calls, the errors and the settings.

Here every caller has to know three steps and their order:

```ts
const discount = findDiscount(cart.books)
const reduced = applyDiscount(totalOf(cart.books), discount)
const price = roundPrice(reduced)
```

Here the caller asks one question, and the rule for the discount can change in one place:

```ts
const price = priceOf(cart)
```

- Imagine that the module is gone. If its work disappears, it was only a detour. If every caller has to do that work again, it earns its place.
- Test through the door that the callers use. When a test has to reach inside, the door is in the wrong place.
- A part that can be swapped needs two real versions. With only one, it is another layer to read.

## Make the right way the easy way

The next person opens one file, copies what stands next to their cursor and takes the shortest way that compiles. A change that looks right in one file should therefore be right for the whole repo.

- There is one way to do each thing. Delete the old way, because someone will copy it.
- Two lists that have to match are one list, and the other one is built from it.
- What nobody outside should touch is not exported.

## Check at the border, trust inside

Data from outside can be anything, such as a URL, local storage, a file or a message from another window. Check it once where it comes in, turn it into a type of your own and trust that type from there on. The typed API of your own backend counts as inside.

A check deeper in the code tells the reader that the types cannot be trusted, and then they have to check everything.

## Keep the rules apart from the framework

A rule of the business is a plain function that takes data and returns data. The component, the route or the command calls it and stays thin. A person can then read and test the rule without knowing the framework around it.

## Make it safe to run twice

People click twice, answers arrive in the wrong order and scripts stop halfway. For everything that changes data, ask three questions:

- What happens when it runs twice? A pay button waits for the answer before it can be clicked again.
- What happens when two of them run at once? The answer of an older search does not replace the newer one.
- What happens when it stops in the middle? A script looks at what is already there and does only what is missing, so it can be started again.

## When a new requirement arrives

Do not attach it to the side. Ask what the code would look like if the requirement had been known from the start. If that is close to today's code, go there. If it is far, show tinas both ways and what each one costs.

First take away what is no longer needed, then add. In less code it is easier to see where the new part belongs.
