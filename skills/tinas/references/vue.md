# Vue

Vue 3 with `<script setup>` and TypeScript. The word is "composable", not "hook".

## State

- Every fact has one owner here too, as the [design reference](design.md) says. What follows from other values is a `computed` and not a `ref` that a `watch` keeps up to date.
- Use `ref`, or `shallowRef` for a value that is only replaced as a whole. Not `reactive`, because it loses the connection when someone destructures it.
- Prefer an event to a `watch`. Reset the related field in the handler that changes the first one, so the reader sees cause and effect in one place. A `watch` is for things outside Vue, such as a chart or a timer.
- Do not wrap a constant or a single property in a `computed` just to rename it. It promises a change that never comes.
- The reverse is a bug. A plain function call or a destructured store does not update, and neither does an object that was built once.
- State that the whole app needs lives in Pinia. State of one screen stays on that screen. Know why a store is needed before you create one.
- When a remount with a computed `:key` looks necessary, some state has the wrong owner. Fix that.

## Composables

- Call them in `setup` or in another composable, never in a callback, a `computed` or a loop.
- Accept `MaybeRefOrGetter` and read it with `toValue`. Pass a getter such as `() => props.id` instead of wrapping a prop in a `computed`.
- A composable does what its name says. A hidden request, redirect or toast inside it surprises the next caller.
- Return a value or use a model. A ref that someone passed in is only read.
- Define the functions first and return a plain list of names, so the end of the file shows what it offers.
- Before you write one, check VueUse and the repo.

```ts
export function useCart() {
  const items = ref<Array<CartItem>>([])
  const total = computed(() => totalOf(items.value))

  function add(item: CartItem) {
    items.value.push(item)
  }

  return { items, total, add }
}
```

## Components

- Use `defineModel` for `v-model`. Give it a default or make it required, and bind the smallest value, such as an id. Treat its value as read only and set a new one.
- A child does not reach into its parent, and a parent does not call into its child. Use a prop, a model, an event or `provide` and `inject`. `defineExpose` belongs in a base UI library only.
- Build variants as separate components from shared parts. A component with many flags is several components in one.
- A parent that only shows a list should not make the requests of its children. Each section can load its own data, because the query cache prevents double requests.
- Render a dialog only when the data it needs is there.
- A link is a `RouterLink` and not a click handler that calls `router.push`, so people can open it in a new tab.
- Use `useTemplateRef` for template refs and `useId` for generated ids.
- Keep labels, `alt` texts, focus and the keyboard working. A component that looks right can still be closed to some people.
- Use the component library's own props and slots before you add markup or CSS. Do not wrap it in a way that hides its API.

## Templates

- Show the states in this order: loading, error, empty, data. Each branch then needs one check.
- No `??`, `?.` or calculation in the template. Give the value a name in the script. A simple comparison is fine.
- The `:key` of a list is a stable id and not the index, or a removed book passes its state to the next one in the list.
- No comments in the template.
- No wrapper element without a purpose, and no prop that equals its default.
- Pass the handler itself, `@click="save"`, when it takes no arguments of its own.

## Server data

The query cache is the source of truth. With TanStack Query:

- A service function only sends what it gets. No defaults, no mapping and no checks, because every caller would inherit them unseen.
- Keep the key, the function and the options of a query together in one `queryOptions`, and use that everywhere.
- Do not send a request with a missing parameter. Say so in the query options with `skipToken`, not at each place that uses it.
- Shape the result with `select` or a `computed`. A copy in a store or a `ref` gets old.
- Use the state the library already has, such as `isPending`, instead of your own loading flag.
- Prefer `mutate` with callbacks to `mutateAsync` in a `try`. The callbacks do what this screen shows, such as a toast or closing a dialog, because they do not run once the component is gone.
- Page, filters and sorting are part of the query key, and a changed filter goes back to the first page.
- An update sends what the person changed. A fixed value in the request overwrites real data.
- Invalidate in the `onSuccess` of the shared `mutationOptions`, so the data is fresh even when someone leaves before the answer comes. An `onSuccess` that a component adds to these options replaces theirs. The query key tells which data changed.

## Forms

- Rules live in the form schema, with the message next to the field. The submit handler and the input stay free of rules.
- The form owns its values, and every other place reads them from there.
- Every field is its own component with its label, error and input. The form puts them in place and submits once.
- A create form keeps its button enabled, so a click shows what is missing. An edit form enables it when something has changed.

## Styling

- A component fills the space it gets. Width, margin and position belong to the place that uses it.
- Use utility classes and design tokens. No hex colours or one-off sizes, no `!important`, no class without a rule behind it.
- Style a state with a `data-*` attribute instead of building class names.

## Interface

- An action that the user may look for stays visible. When it is not possible, disable it and say why in a tooltip.
- Show an error where the user is working. A field error goes next to the field and a failed request goes into the form as an alert. A toast is for something that finished elsewhere.
- Filters, sorting, the page and the chosen view belong in the URL, so a reload or a shared link keeps them.
- One loading sign per area and one scrollbar per screen. Reserve the space of images and late content, so nothing jumps.
- Closing a form with changes asks first. Closing an untouched one just closes.
- Numbers, dates and currencies go through the i18n library, never through string building.
- Use the plural rules of the i18n library and keep HTML out of messages. Every language gets the new key, and a key that nobody uses goes away.
- Translate where the text is shown, so a key can be found by search. Write every key out in full.
