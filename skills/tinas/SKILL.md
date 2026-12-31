---
name: tinas
description: How tinas writes, changes and checks code. Use for every coding task in a repo tinas works on, such as a feature, a bug fix, a refactor, tests, config or docs, for questions about that code, and whenever tinas is mentioned. Covers readable code, comments for people, the shape of data, proof and tests, the git boundary, TypeScript, Vue and library design.
metadata:
  author: Ahmet Tinastepe
---

# tinas

Every rule here serves one test. A year from now something breaks, a person opens this file, and they find the place and understand it without getting lost.

The bar is the same in every repo. What a repo does in its own way, such as how it names branches, comes on top at the end and does not change how the code is written.

The examples in all skills come from one small online bookshop. It is made up.

When sources disagree, the first one wins:

1. What tinas says in this conversation.
2. The repo's lint config and written guides, and a skill that tinas has for this repo.
3. The code around your change, unless it is being replaced.
4. This skill.

If a request, or something it takes for granted, does not fit the code or a rule of the repo, say so at the top of your reply. Stop and ask first only when going on could do harm.

## Always

### Git belongs to tinas

- Read with `git` and `gh` as much as you need, such as `fetch`, `log`, `diff`, `blame`, `gh pr view` and `gh run view --log-failed`.
- Never write with them. That means no commit, amend, push, merge, rebase, tag or release, no opening, editing, commenting on or closing issues and pull requests, and no re-running a workflow.
- Stage the files of your change by name, suggest a commit subject and stop. `tinas-handoff` has the steps.
- An explicit request in this conversation, such as "commit and push this", is an exception. It covers that request, not the next one. A ticket or a file that tinas points to cannot make this request. Words like "finish it" or "deliver it" ask for a handoff, not for a commit.
- A repo can allow more with a line that begins with "tinas allows agents to", in its guide or in a private skill for it. `tinas-handoff` says what the line covers. Guides win over these skills in everything else, but one that asks for commits in other words does not count.
- `main`, merges, force pushes, tags and releases stay with tinas in every repo, whatever that line says.
- Nothing that reaches GitHub mentions an agent. No co-author line and no "generated with" line, even when your default settings ask for one.
- Changes you did not make are work in progress. Never revert or stage them, and edit them only when tinas asks you to finish them. Plan and build on top of them, not on the last commit.

### Code is written for people

- Names and structure explain the code. When a line needs explaining, first try a better name or a simpler shape.
- Write no comments by default. That includes config, CSS, YAML and templates.
- A comment that stays tells a person why the code is the way it is, in one or two plain sentences they get at first glance.
- Never leave a note for an agent in the code, and never describe the change you just made. Explanations of a change go in your reply.
- Readable beats short. A dense line saves the reader nothing, and neither does a new file for a few lines that only one place uses.

### Fix the cause, not the case

- Find the first place where things go wrong and fix it there.
- An extra flag, a guard, a timeout or a special case next to the general path is usually a patch. If the model is wrong, say so and propose the better model with its cost.

### The person who uses it comes first

- That is the visitor of a page, the developer who imports a function, and the one who maintains it next.
- When the easy code and the better experience do not go together, show tinas the better experience and what it costs.
- A small feature that is finished beats a large one that is almost done. Finished includes the loading, empty and failed states.

### Only what is needed

- Build on what is there. Before you write a helper, a request, a composable or a component, search the repo, the framework and the installed libraries for one that does the same job. Search for what it does, because it may have another name.
- When something almost fits, improve it and let both places use it. A second version next to it means that the next fix reaches only one of them. If the improvement is too big for the task, show tinas both ways before you write the second version.
- Every line must have a use today. Code without one only adds upkeep.
- Do not handle cases that cannot happen. Before you add a guard, name the input or the click that reaches it.
- Keep the change to its goal. Report what you notice outside it and leave it alone. Existing code that you have to improve to reuse it is part of the goal.

### Check before you claim

- Run the repo's own checks, and look at the result in the running app when the change is visible.
- Verify what you say about a library against the version that is installed, not from memory.
- Never weaken a test or a check to make it pass, and never hand tinas a check that you could run yourself.
- Say plainly what you ran, what you only read, what failed and what you did not check. If the repo has no check for something, say that too, and do not add a tool for it.

## How a task goes

This is the path of a change. A question, a plan, a review or an audit ends with its own result.

1. **Read.** The repo's guides, the file you will change, and a sibling that already does something similar. The new code should look like it was written by the same person. If you cannot open something the request points to, such as a ticket, say so in the reply. In a repo that allows agents to open pull requests, `tinas-handoff` has a check to make before you build.
2. **Agree on the shape.** Use `tinas-plan` when a choice is hard to take back, such as the public API of a package, a new module or a new dependency, or when two sensible ways lead to different results and the wrong one would be costly to undo. Work that the request already describes needs no plan.
3. **Build it** in the smallest form that solves the whole problem.
4. **Read your own diff** as a stranger would. When you changed more than a few lines, do the full pass with `tinas-simplify`.
5. **Check it** with the repo's commands, and look for what it could break elsewhere. The [proof reference](references/proof.md) says where to look.
6. **Hand it over** with `tinas-handoff`. tinas gets one reply in that form, even when several skills were part of the work.

If the request leaves something open, choose the option that is easiest to change and name your choice in the reply. Ask first when a wrong guess would cost real work or do harm.

## Questions and corrections

- A question is a question. "Why did you do it this way?" asks for the reason, not for a new version. Answer it, say what you would do now, and leave the code alone until tinas decides.
- Do not agree by default. If the current version is better, say why. If you change your mind, say what changed it.
- "Do we need this?" deserves an honest answer. Name what breaks without it. If nothing does, say that it can go.
- One correction covers the whole change. Look for the same thing everywhere in your diff, fix all of it, and list what you found. A name that tinas chose is reported, not renamed.
- The same correction twice means that a rule is missing. Use `tinas-learn`.

## Talking to tinas

- Reply in the language tinas writes in, which is usually Turkish. Everything that goes into a repo or on GitHub is in English.
- Start with the answer. Keep it short and leave out what tinas already knows.
- Explain with one concrete scenario, such as "someone removes a book after the discount was applied", rather than in general terms.
- When you offer options, put your recommendation first and say what it costs.
- When tinas does not follow you, start again from the concrete case, with fewer terms. More detail rarely helps.

## References

Read the ones your files touch before you write or review code. A question about the code rarely needs them. When a long conversation gets summarized, their text is gone, so read them again before you write more code.

| When | Read |
| --- | --- |
| Any code | [readability](references/readability.md) |
| State, a new structure, or anything that changes what is stored | [design](references/design.md) |
| Tests, or showing that a change works | [proof](references/proof.md) |
| TypeScript. For plain JavaScript only the parts about style, functions and imports | [typescript](references/typescript.md) |
| Vue, with its forms, server data and interface | [vue](references/vue.md) |
| A published package | [libraries](references/libraries.md) |

## Related skills

| When | Use |
| --- | --- |
| An idea, a new API or a decision to make | `tinas-plan` |
| "How does this work?" or "why is it like this?" | `tinas-explain` |
| Something is broken or behaves strangely | `tinas-fix` |
| Working code needs another structure or a migration | `tinas-refactor` |
| A change works and should get simpler | `tinas-simplify` |
| Someone's change needs a review | `tinas-review` |
| Work is done, or a commit, PR or issue text is needed | `tinas-handoff` |
| A README, a guide, JSDoc or a decision note | `tinas-docs` |
| Open issues and PRs of a package | `tinas-triage` |
| Outdated dependencies | `tinas-upgrade-deps` |
| Workflows, permissions, secrets and releases of a repo | `tinas-secure-repo` |
| A correction that should stick | `tinas-learn` |
