# Proof

How to show that something works. Code that compiles is not proof, and neither is a green test run when no test covers the change.

## Look at the real thing

| Change | Proof |
| --- | --- |
| Something visible | The same screen before and after, at the same size, with its loading, empty and failed states |
| A bug fix | The same steps fail before the fix and work after it |
| A refactor | The old and the new code give the same result for the same input |
| Speed | The same measurement before and after, several times |
| A new API | The usage example runs |
| A command or a build | Its real output, not one from memory |

"Before" is the base branch, not an old version that you rebuilt from memory. `git archive main | tar -x -C <empty folder>` gives you a copy without touching the repo. If nothing is committed yet, copy the files to a temporary folder before your first edit. When a check passes too easily, suspect the check first. Look at every screenshot you take, because it is easy to capture the wrong page.

A script that anyone can run again is better than one look. Leave it in a temporary folder outside the repo and give the command in your reply.

## Say how you know

There are four levels, from weak to strong:

1. You assume it.
2. You read it in the code or in the source of the library.
3. You ran it.
4. You saw it in the running app.

Take the facts that the change depends on as far as is cheap, and say which level you reached. A result that is not clear is not a pass. A run with data you made up shows what the code does with that data, not that such data exists. For that you need a real response or the documentation.

## What it could break elsewhere

A list of callers is not enough, because a search finds those in a second. Look where a search stops:

- what an API returns, and what is already stored in a database, a file or a browser
- a cache, a feature flag, or a key that is built from parts
- code that reads a text which other code has written
- the order in which things run, such as when a component goes away before the answer arrives
- another repo that uses this code

A risky change is often safe because of one fact, such as "nothing else reads this key". Find that fact and prove it by running the real code. An explanation that sounds right proves nothing.

For a large or risky change, let someone try to break it who does not know your reasons. If your tool can start a second agent, give it the goal and the change, but not your conclusion. Only what it could make fail counts.

## Tests

Imagine two edits to the code. Someone breaks the behaviour, and the test has to fail. Someone rewrites the inside and the behaviour stays, and the test has to pass. Rewrite or delete a test that gets one of them wrong.

- A test name is a sentence about behaviour, such as `the discount stays while three books are left`. Reading only the names should explain the feature.
- Test what a user of the code can see, not how it works inside and not the library underneath. An internal function gets its own tests only when it has many cases that are hard to reach from outside.
- Write the expected value as a plain value that comes from the requirement. A test that calculates it the same way as the code agrees with every mistake.
- A test that something does not happen needs a partner where it does happen. The discount stays with three books and goes away with two. Without the second test, the first one also passes when nothing ever changes the discount.
- When a test or a saved screenshot disagrees with your change, find out which one is right. Change the test only when the behaviour is meant to be different now, and say so in your reply.
- Do not mock what you can run. Mock only what you cannot run here, such as a payment provider, and let the mock answer what the real one answers. Take that from a recorded response or from its types.
- Write one test, make it pass, then write the next. Tests that are written all at once check what you imagined.
- A bug fix starts with a test that fails. A second test may pass right away, because the fix already covers it. Run it against a copy of the old code, or break the code once, and watch it fail. A test that never failed proves nothing.
- Skip a test that needs a large setup, exact timing or many mocks. It costs more than it protects. Use a script or the running app instead and say so.
- Fixtures use everyday things, such as a book or an order, and no names of real companies or customers. Test people are called `ahmet` and `tinastepe`.
- Types that people rely on get type tests in `*.test-d.ts`. In a repo that has `fast-check`, parsers and anything that is written and read back get property tests with it.
- In an app, follow the repo's guide on when to add tests. Without one, add them for logic that would break silently.
