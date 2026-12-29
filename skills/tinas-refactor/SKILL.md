---
name: tinas-refactor
description: Change the structure of working code while its behaviour stays the same, such as a move, a split, a rename, a cleanup of an area or a migration to a new library or pattern. Records the behaviour first, moves in small steps and deletes the old way. Use when tinas asks to refactor, restructure, migrate, port or replace something that already works, or asks where the structure should get better.
metadata:
  author: Ahmet Tinastepe
---

# Refactor

The structure changes and the behaviour does not. If you find a bug or a missing feature on the way, report it or make it a step of its own. Otherwise nobody can review the change with the simple question "does it still do the same?".

To tidy the change you just made, use `tinas-simplify` instead.

If tinas asks where to begin, look at the files that changed most often in the last months. A better structure pays off where people work. Look there for one idea that is spread over many small files, for a part that is as hard to use as to write, and for code that no test can reach. Name the best candidate and why.

## 1. Record what it does today

Before anything moves, record the behaviour in a form that can run again. That can be the existing tests, a few new ones, a script that saves the output, or screenshots of every state. A type check is not enough.

Keep the record outside the repo, unless it is a test that should stay. Record the odd parts too. Keep an odd behaviour, and ask tinas in the reply whether it is wanted.

**Done when** the record covers every state you are about to touch, and two runs on today's code give the same result.

## 2. Name the target

Say what you would build today, knowing everything the code has to do. Name the folders, the main types and who owns what. The [design reference](../tinas/references/design.md) of the `tinas` skill helps with the shape.

Agree on it with `tinas-plan` first when it could break users you cannot see, or when it goes further than tinas asked.

**Done when** you can name the layers, branches or states that the target does not need any more. If there are none, it only looks different, so say that and stop.

## 3. Take away first

Delete what nobody uses, wrappers with one caller and checks that can never fail. Then there is less to move. Keep this in commits of its own, so that each one is easy to read.

**Done when** a search finds a use for everything that is left, or your reply names it as something that code outside the repo may use.

## 4. Move in small steps

- Make one step, compare with your record, then make the next. Each step works on its own and can be one commit.
- Do the first case by hand. When many more look the same, write a small script for them, try it on the first case and read what it changed.
- Build what the new structure needs. Do not carry the old shape over line by line.
- Move all callers and delete the old way in the same piece of work. Two ways that live side by side "for now" tend to stay. When there are too many callers for one commit, add the new way, move the callers in groups and delete the old way last. Put that last step in the plan before you begin. In a published package the old way is a promise, so ask tinas how it ends.
- In code that is on its way out, only delete.
- After a rename, also search strings, translations, docs, config and tests for the old name.
- Ask who has already saved the old shape, such as a browser, a database, a file or a link. Tests rarely show this. Code that reads the old shape may stay at the place where the data comes in, and your reply says when it can go.

**Done when** a search for the old way finds nothing, except what your reply names with its reason.

## 5. Prove that it is the same

Compare the old and the new code with your record, in the way the [proof reference](../tinas/references/proof.md) describes.

Then read the result as a stranger. If it is not easier to follow than before, take it back and say so.

**Done when** the whole record has run on the new code and every difference is explained, also one that looks like an improvement.

## Result

1. What is simpler now, in one or two sentences.
2. How you recorded the behaviour, and what the comparison showed.
3. What is gone.
4. Differences and bugs you found, if there are any.

Then continue with `tinas-handoff` and put this into that reply.
