---
name: tinas-explain
description: Explain how code works or why it is the way it is, so that tinas can find their way in it, without changing anything. Use when tinas asks "how does this work", "why is it like this", "where does this value come from" or "where should this live", comes back to old code or takes over code from someone else. For something that is broken, use tinas-fix.
metadata:
  author: Ahmet Tinastepe
---

# Explain

After the explanation, tinas can work in this code without you. Nothing in the repo changes.

## 1. Know what the question is for

Someone who wants to change the code needs other things than someone who reviews it or meets it for the first time. Go deepest there and skip what tinas already knows.

**Done when** you can say which of the three it is.

## 2. Find out how it works

Follow one real case through the code, from what a person does to what they see. Read the source of a library when the answer lies there. When reading leaves a doubt, run it and look, in a copy outside the repo. `git archive` gives you that copy, for an older version too.

**Done when** you can name the file and line for every stop of the case, and have run what reading left open.

## 3. Find out why

The code shows what it does, not why. Look for the reason in the history with `git log -L` and `git blame`, or with `git log -S` for code that is gone. Then look in the pull request and its comments, in issues and in the repo's guides.

If the record does not say why, tell tinas that. Never invent a reason that sounds good.

When tinas remembers it differently, say first whether that was ever true and which change ended it. Then compare the two in a small table.

**Done when** every reason links the commit, the pull request or the line that says it, or is marked as your guess.

## 4. Explain it

- Start with the answer in one or two sentences.
- Then tell one case from start to end, such as "someone adds a book to the cart and pays". Name the files in the order in which the case reaches them.
- Use the common name of a pattern, so tinas can look it up, and say in plain words what it means here.
- Draw it only when words are not enough, such as when many parts work together. Begin with two parts and add the others one by one.
- Name what would surprise someone who edits this code tomorrow.
- When tinas seems to doubt the code, say whether you would keep it and why.
- Then stop. tinas asks when they want more. For code that tinas wrote, a few short paragraphs are enough.

"Where should this live?" gets a recommendation. Look at who owns the data, who uses it and what the siblings do.

**Done when** the text leads from the first action to the result without a gap, and every stop names its file.

## Result

The explanation itself, not a report about your search. One line says what you ran and what you only read. If a name, a comment or a guide turned out to be wrong, add it in one line at the end.
