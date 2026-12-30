# tinas skills

[Agent Skills](https://agentskills.io) that make a coding agent work the way I do.

It comes down to a few ideas:

- Code is written for people. When something breaks a year from now, I want to open the file and find my way without help.
- Names and structure explain the code. A comment is rare, short and always written for a person.
- A bug gets fixed at its cause. A patch on top of a patch is not a fix.
- Good code starts with the shape of the data. With the right shape, most conditions disappear.
- "It works" needs proof. The agent says what it ran, what it only read and what it did not check.
- Every line has a use today. Everything else is upkeep.
- The bar is the same for every project. Branch names and the form of a pull request differ, so the agent reads them from the repo, at the very end.
- Git is mine. The agent stages the files, suggests a commit message and writes the pull request text in the chat. I commit, push, merge and comment. A project can allow more with one line, up to a draft pull request.

## Install

With the [skills](https://github.com/vercel-labs/skills) CLI, for all your projects:

```bash
pnpx skills add tinas/skills --skill='*' -g
```

Leave out `-g` to install them into the current project only. To get the latest version later, run:

```bash
pnpx skills update -g
```

An agent loads a skill when it thinks that the skill fits. To make sure that the main one always applies, add a line to your `CLAUDE.md` or `AGENTS.md`:

```md
Follow the `tinas` skill for every coding task.
```

The details are in reference files next to the skills. With `-g` they are outside your project, so Claude Code needs your permission to read them. To give it once, add this to `~/.claude/settings.json`:

```json
{
  "permissions": {
    "allow": ["Read(~/.claude/skills/tinas*/**)"]
  }
}
```

## Skills

| Skill | What it does |
| --- | --- |
| [tinas](skills/tinas) | The main one. How I write and check code, what the agent never does, and how to talk to me. Links to references for [readability](skills/tinas/references/readability.md), [design](skills/tinas/references/design.md), [proof and tests](skills/tinas/references/proof.md), [TypeScript](skills/tinas/references/typescript.md), [Vue](skills/tinas/references/vue.md) and [libraries](skills/tinas/references/libraries.md) |
| [tinas-plan](skills/tinas-plan) | Agrees on the shape before the code. Shows how it will be used and asks only what is open |
| [tinas-explain](skills/tinas-explain) | Explains how code works and why it is like that, with links to the record |
| [tinas-fix](skills/tinas-fix) | Makes a bug fail on command, finds the first wrong step, fixes it there and proves it |
| [tinas-refactor](skills/tinas-refactor) | Changes the structure in small steps and proves that the behaviour stays the same |
| [tinas-simplify](skills/tinas-simplify) | Takes away everything a change does not need and reads the rest like a stranger |
| [tinas-review](skills/tinas-review) | Compares a change with the request, reads it line by line, along the data and beyond the diff, then drafts comments in my voice |
| [tinas-handoff](skills/tinas-handoff) | Stages the work, suggests commit subjects and writes pull request and issue texts |
| [tinas-docs](skills/tinas-docs) | Writes docs, changesets and decision notes in plain English |
| [tinas-triage](skills/tinas-triage) | Sorts the issues and pull requests of a package and drafts the answers |
| [tinas-upgrade-deps](skills/tinas-upgrade-deps) | Updates dependencies in small, checked steps |
| [tinas-secure-repo](skills/tinas-secure-repo) | Checks workflows, permissions, secrets and releases, and proposes fixes by risk |
| [tinas-learn](skills/tinas-learn) | Turns a repeated correction into a rule at the right place |

## Customs of a project

Some projects have their own form, such as a ticket number in the branch name. It does not belong here. Put it in the guide of that repo, or in a small private skill that holds only the difference:

```md
---
name: bookshop-handoff
description: The form of branches, commits and pull requests in the bookshop repos. Use together with tinas-handoff.
---

- A branch starts with the ticket, such as `SHOP-123-cart-discount`.
- A pull request starts with a link to the ticket.
```

`tinas-handoff` looks there first and uses its own defaults for the rest.

By default the agent never commits. If a project should get its pull requests from the agent, for example from a job that runs at night, add this line to its guide:

```md
tinas allows agents to commit, push their own branch and open draft pull requests.
```

Protect `main` on GitHub before you do that. The line tells the agent what it may do, but only the protection stops it.

## Make it yours

These are my preferences, not general advice. Fork the repo, rename the skills and replace what you disagree with. The most useful part to change first is [the list of rules that always apply](skills/tinas/SKILL.md#always).

## Credits

I learned how to build a repo like this from [mattpocock/skills](https://github.com/mattpocock/skills) by Matt Pocock, [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan and [antfu/skills](https://github.com/antfu/skills) by Anthony Fu. Some of the ideas come from them too, and the `CREDITS.md` of each skill says which ones. All three are MIT licensed.

## License

[MIT](LICENSE)
