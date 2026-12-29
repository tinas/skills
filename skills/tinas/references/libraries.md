# Libraries

For packages that other people install. When you set up a new one, follow the layout of the newest package of tinas instead of inventing one.

## API

- Write the code a user will write, before you write the code that makes it work. If the example needs an explanation, change the API.
- One way to do one thing. A second way needs a reason that a user would recognise.
- Extend, do not wrap. When the package builds on another library, everything that library offers still works, with the same names.
- Options with a good default are fine when they are flexibility that the package is meant to have. An option that nobody asked for is upkeep.
- Every option, export and type is a promise that has to be kept for years. Before you add one, ask whether people can do it well in their own app. Keep what is internal out of the entry file.
- Changing the public API by accident should make a check fail. Type tests cover the types, and a test that lists the exports covers the rest.
- Do not guess what the caller means. Derive what is certain, ask for the rest in the type.
- TypeScript already prevents wrong use, so the package does not check for it again. Check at run time only what types cannot see, such as external data and things that happen at the same time.
- A package does not decide for the app. No built-in texts, no toasts and no storage unless that is what the package is for.
- Work at the level of the problem. If one case needs a special rule, look for the rule that covers all of them.
- Adding is easy and removing is a breaking change. When you are not sure, leave it out and write down why.

## Public code

- The code follows the same rule as everywhere, no comments. The exception is short JSDoc on what the entry file exports.
- Write a summary only when the name and the type do not say it. Mention behaviour that surprises, such as throwing, skipping or keeping a value.
- `@category` groups the API reference, `@defaultValue` names a default, `@internal` marks what only sibling packages use. No `@param`, `@returns` or `@example`, because examples live in the guide.
- Look at what a user sees when they hover over a value. A long computed type there is a bug of the package.

## Tooling

| Topic | Choice |
| --- | --- |
| Toolchain | [Vite+](https://viteplus.dev/guide/). `vp check` formats, lints and checks types, `vp test` runs the tests, `vp pack` builds the package |
| One command for everything | `vp run ready`, which runs `vp check && vp run -r test && vp run -r build`. CI runs the same command |
| Package manager | pnpm, pinned in `devEngines.packageManager`. Versions live in the catalog with `catalogMode: prefer` |
| Docs | VitePress, with the API reference made by TypeDoc |

These are the defaults for a new repo. Take the format, lint and folder setup from the newest package, where it is up to date. An older repo keeps its own config until tinas decides to move it.

## Versions and releases

- Pull requests are squashed, so the title of the pull request becomes the commit.
- A change to the API or the behaviour of a published package gets a changeset. Maintainers write it, on a contributor's pull request too. Docs, playgrounds and tests need none. `tinas-docs` says how to write it.
- Releases run in CI with npm trusted publishing and wait for a person to approve the staged version. An agent never publishes, tags or approves anything.

## Safety of the repo

- Workflows start with `permissions: {}`, and each job gets only what it needs. Only the job that publishes has `id-token: write`.
- Actions are pinned to a commit SHA with the version in a comment, and checkout uses `persist-credentials: false`.
- A workflow on `pull_request_target` never runs code from the pull request.
- A new dependency needs a reason. Prefer none, then a small one that is maintained.

## Guides in the repo

A package has a `CONTRIBUTING.md` for people who want to help and a `CLAUDE.md` for what the code cannot show. `tinas-docs` says what belongs in each.
