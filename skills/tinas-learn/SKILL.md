---
name: tinas-learn
description: Turn a correction or a repeated preference into a rule at the place where it works best, such as a type, a lint rule, a test, the repo's guide or these skills. Use when tinas gives the same correction twice, says "from now on", "always" or "remember this", or asks to update these skills.
metadata:
  author: Ahmet Tinastepe
---

# Learn

A correction that only lives in one conversation will be needed again. Put it where the next person or agent cannot miss it.

## 1. Understand the rule

Say it in one sentence, with the reason and one example. Without the reason, nobody can judge a case that the rule does not name.

It becomes a rule when tinas says so, or when it came up at least twice in different places. A good idea from someone else's work can become one too, when tinas agrees to it. Something that was right once, for one file, is not a rule. If you are not sure, ask.

Check whether it contradicts something that is already written. Then show both and ask which one holds.

**Done when** you have the sentence, the reason and the example, and nothing that is written disagrees with them.

## 2. Choose the place

Take the first one that works.

1. **Make it impossible.** One owner, one way, a type that does not allow it, or the wrong option removed.
2. **Let a tool find it.** A lint rule or a CI check whose message says what to do.
3. **A test**, when it is about behaviour.
4. **The repo's guide**, or a private skill of tinas for it, when it only holds there.
5. **These skills**, when it holds in every repo and needs judgement.

A rule that a tool checks is removed from the text. If a written rule was broken again, more text will not help, so move it up in this list.

**Done when** you can say why each place above it does not work. A new check has also failed on the mistake that led to it.

## 3. Change these skills

The source is [tinas/skills](https://github.com/tinas/skills). Work in the local clone and not in the installed copy, which the next update overwrites. If you do not know where the clone is, ask.

- Read the file first. Improve an existing line before you add a new one, and remove what the new rule replaces.
- One rule, one place. General rules go in `tinas` or its references, and the steps of a task go in its own skill.
- Write the rule and the reason in one or two sentences. Add an example only if the rule is unclear without it, and take it from the bookshop.
- Say what to do. A ban puts the wrong thing into the reader's head, so keep it for real limits and name the right way next to it.
- Leave out what a good agent does anyway. If nothing would change without the line, delete the line.
- A step with its own heading ends with a line that begins with **Done when**. Without it, an agent moves on as soon as the step feels finished. The line names a sign that anyone can check, such as "the command fails with this symptom". "You understand the problem" is not one. Leave the line out when the step is a single action or choice, because there it adds nothing.
- If a skill should have been used and was not, improve its `description`. The text inside was never read.
- Make a new skill only for a kind of work that comes back and has its own steps.
- Add a changeset that says what the agent does differently from now on.

**This repo is public.** Leave out everything that comes from an employer, a client or a private conversation, such as company and product names, repos, people, tickets, addresses, screenshots, code and quotes. Turn the example into an everyday one. If the rule makes no sense without the private part, it belongs in place 4.

**Done when** you have read the changed file from the top, nothing in it says the same twice or the opposite, and the changeset is written.

## 4. Fix the case itself

The rule does not replace the fix. Correct the code that led to it.

**Done when** a search through the rest of the change finds the same mistake nowhere else.

## Result

Show the rule as it is written now, say where you put it and why not higher in the list, then continue with `tinas-handoff`.
