---
name: tinas-simplify
description: Make a working change smaller and easier to read without changing what it does. Take each added piece away, keep only what proves that it is needed, then check names, order and comments. Use after a feature or a fix works, before a handoff, or when tinas asks to simplify, clean up or tidy a change, or says that it is too complex or hard to follow.
metadata:
  author: Ahmet Tinastepe
---

# Simplify

The result does exactly the same with less to read. The measure is the number of things a reader has to keep in mind, not the number of lines.

## Limits

- Work on the current change only, which is the uncommitted diff or the branch compared with its base.
- Do not change behaviour. If you find a bug, report it.
- Do not tidy code around the change. Report what you see there. Existing code that the change should have reused is part of the change.
- Read the [readability reference](../tinas/references/readability.md) of the `tinas` skill first, and the one for the language of the change.

## 1. Take pieces away

Say in one sentence what the change is for. Then go through everything the diff adds and ask what breaks if it is gone. Try it instead of guessing. Run the checks after each small group and put back what turned out to be needed.

| Piece | It stays when |
| --- | --- |
| Helper or composable | It is used more than once, or its name explains a step that is not obvious |
| Component | It has a meaning of its own and the reader does not have to jump back and forth |
| File | Several files use it, or it is a topic of its own. Otherwise it moves into the file that uses it |
| Code that does a whole job, such as a request or a format | Nothing in the repo does the same job. Search again, because now you know exactly what it does |
| Option or parameter | Someone passes a different value today, or it is flexibility that the package is meant to have |
| Type | It is exported or used twice, or its name helps |
| Guard, fallback or `try` | You can name the input that reaches it |
| `computed`, `ref` or `watch` | The value really changes and cannot be derived or set in a handler |
| Wrapper element, prop or class | The screen looks or behaves differently without it |
| Dependency | The repo and the platform cannot do it well |
| Test | It protects behaviour that no other test protects |
| Comment | A careful person would break the code without it, and the reason is outside your own code |
| Edit that the purpose does not need | Never |

Look for the opposite too. When two places do the same job, or one function does two jobs, a new piece makes the code simpler.

Keep what handles a real case, such as an empty list, a double click or a failed request.

**Done when** every piece that the diff adds is gone or has its reason from the table.

## 2. Read it as a stranger

Open each file and read it from the top, as if you were looking for a bug a year from now.

- Is it easy to trace where a value comes from and what changes it?
- Do the names tell the story without opening another file?
- Does the order of the file follow the order in which things happen?
- Is there a line you had to read twice? Split it, or give each property its own line.
- How many files did you open to follow one click? Put together what you always had to read together.
- Does it look like its siblings?
- Would every comment help a person who has never seen this code? Rewrite or remove the ones that would not.

**Done when** you have read every changed file like this and the last read changed nothing.

## 3. Check it

Run the repo's checks on the final version. When the change is visible, look at the screen again.

## Result

Say what you removed or changed and why, in a short list, and what you kept although it looks removable. Give the size before and after with `git diff --stat`. List what you noticed outside the change. When this is only one step of a task, leave the report out and mention what tinas has to decide.
