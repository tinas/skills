# tinas-skills

## 0.1.3

### Patch Changes

- 26aa771: The agent invalidates the cache in the shared options of a mutation and keeps only what the screen shows, such as a toast or closing a dialog, in the callbacks of `mutate`. The list stays right when someone leaves the page during a request.

## 0.1.2

### Patch Changes

- df556ad: The agent removes a cast, an `any` or a `!` and runs the type check before it keeps one, so the ones that do nothing no longer stay in the code.
- df556ad: When the agent looks for a bug with a saved request or a log, it keeps tokens and personal data out of the repo, its commands and its replies.
- df556ad: The agent no longer takes its own made-up data as proof that a case exists. It looks for a real response or the documentation before it reports a bug or adds a fallback.
- df556ad: When the agent updates dependencies, it treats a step from `0.3` to `0.4` like a major version and reads the changelog first.

## 0.1.1

### Patch Changes

- 29c98c4: The agent splits less and reuses more.
  
  - Code stays in the file that uses it until a second file needs it. A `constants/` folder is only for what several files share.
  - It improves something that almost fits instead of writing a second version. Two places that do the same job share it, and no longer wait for a third.
  - An object with another object inside gets one property per line.
  - After a long conversation was summarized, it reads the references again before it writes more code.

## 0.1.0

### Minor Changes

- 477aee2: The first set of skills.
