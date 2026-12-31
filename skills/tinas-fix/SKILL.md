---
name: tinas-fix
description: Find the real cause of a bug and fix it there, with proof. Use when something is broken, flaky, slow or behaves strangely, when a test or CI fails, when tinas asks why something goes wrong, or when an earlier fix did not hold.
metadata:
  author: Ahmet Tinastepe
---

# Fix

If tinas only asks why something goes wrong, do steps 1 to 3, explain it and stop.

## 1. Make it fail on command

Write down what someone does, what happens and what should happen.

> Someone has four books in the cart and gets the discount for three or more. They remove one book. The discount should stay, but it is gone.

Then build one command that shows it, such as a test, a script against the running app or a saved request that is sent again. Theories come after it, because without it everything is a guess.

A saved request, a log or a recording often holds a token or the data of a real person. Keep the file outside the repo and let the command read secrets from environment variables. When you show output, write `<hidden>` in their place, because a reply is easily copied into an issue.

Then make the case smaller. Take away one book, one field or one click at a time, as long as it still fails. What is left points at the cause and becomes the test.

If it fails only sometimes, make it more likely first, with a loop, a slow network, a long list or two quick clicks. If you still cannot see it, stop. Say what you tried and what would help, such as a recording or a log. A fix for a bug that nobody has seen is a guess, and tinas decides whether to take it.

**Done when** you have run the command on the small case and it

- fails with exactly this symptom, and not with another error nearby
- gives the same answer every time
- takes seconds

## 2. Learn why the code is like this

Read the code and its history with `git log -p`, `git blame` and the pull request. Strange code often protects something. The behaviour may even be intended, and then the fix belongs in the docs or the name.

**Done when** you can say what the code protects, or that neither the history nor the pull request says it.

## 3. Find the first wrong step

Follow the data from the input to the symptom and find the first place where it is wrong. The place that throws the error is often not that place.

When it is not obvious, write down the three to five most likely causes, and for each one what you would see if it were true. "If the discount is stored in a second place, it comes back after a reload." Show tinas the list, because they may know the answer, and go on without waiting. Do the check that rules out the most, change one thing at a time, and repeat until one cause is left.

If you cannot see the state, log it. Start every line with the same mark, such as `[cart-discount]`, so that one search finds all of them when you remove them.

For a library, read the source of the installed version.

If two fixes have already failed, stop fixing. Write down what both of them took for granted and test that first.

**Done when** you have changed only the cause and seen the symptom go away and come back. Everything you changed for other ideas is taken back, also a line that "might help".

## 4. Decide where the fix belongs

Ask first whether the state that caused it is allowed to exist. An empty cart is allowed, so the code that broke has to handle it. A paid order without books is not. A check would only hide it, so find what created it.

Look for these, in your own fix and in the code around it. Each one treats a symptom:

- a flag, or a second copy of something that is already stored
- a timeout, a retry or a forced remount
- an error that is caught and forgotten
- a check for `undefined` in a place that should never get one
- a special case for the value in the bug report
- the same fix in several places

The honest fix may be a different structure. Build it when it stays in the code that has the bug and you can see every caller in the repo. If an app outside the repo may use that code, name this gap too. When the fix goes further, such as a published API, many files or a behaviour that people rely on, stop, show both with their size and recommend one.

When production is down, a small patch first and the real fix next is fine, as long as you call it a patch.

**Done when** you can say why the wrong state cannot come up again, or tinas has both fixes with their size.

## 5. Prove the fix

1. Write a test that fails without the fix, and see it fail for the right reason. The [proof reference](../tinas/references/proof.md) of the `tinas` skill says when a test is not worth it.
2. Apply the fix and see it pass.
3. Run the repo's checks.
4. Repeat what the person did in step 1, in full and not only the small version. Then try what is next to it. If removing a book was wrong, change its quantity too.

If the repo does not want a test here, do the rest and say so. If there is no place where a test could catch the real case, that is a finding of its own, because the structure hides the bug. Tell tinas.

**Done when** all four have happened, or your reply names the one that is missing.

## 6. Look for its siblings

Search for the same mistake elsewhere, by what the code does and not only by its name. Fix it where it has the same cause in the same module.

If it took long to find the cause, propose the one log line or error message that would have shown it right away.

**Done when** every place you found is fixed or in your reply.

## Speed

If nobody waits for it, leave the readable version alone. Otherwise:

1. Measure what a person waits for, with a realistic amount of data. Say before you start which result would change your mind.
2. Find out what takes the time with a profiler, not by reading the code.
3. Try the simple answers first. Do not do the work, do it once, do it less often, do it later. Making it faster comes last.
4. Run both the way people use them, so as a production build and with the same cache. Run the old and the new version in turns, at least five times each. Give the middle value and the range. A difference smaller than the range is no difference.
5. Make sure that the work really happened and that nothing failed. A request that is refused is fast too.
6. Say what limits it now, and how much of the whole wait you saved. Making a step that takes 5 percent of the time twice as fast helps nobody.

## Result

Continue with `tinas-handoff`. Its reply is the only one, and for a bug it also has:

- the cause, with a concrete scenario and the file and line
- the smaller patch you did not take, and why
- the siblings you found, and a case you could not test
