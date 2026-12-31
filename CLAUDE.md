# tinas skills

Agent Skills that describe how tinas works. `skills/tinas` holds the rules that always apply and the references, and every `skills/tinas-*` holds the steps of one kind of task. There is no build, only Markdown. The one dependency is Changesets, for the version and the changelog.

This repo follows its own skills. Read `skills/tinas/SKILL.md` before you change anything, and `skills/tinas-learn/SKILL.md` before you add a rule.

## Rules for this repo

1. A person can read every skill from top to bottom and agree or disagree with it. If a rule needs an explanation from its author, rewrite it.
2. One rule lives in one place. A task skill links to the references and does not repeat them.
3. Every rule has its reason, unless it is obvious. An agent needs the reason for the cases that the rule does not name.
4. A rule is something that tinas said, did more than once, or chose to take over from someone else's work. It is written in our own words and stands where it belongs. When it disagrees with what tinas does, tinas wins. General advice that any agent already follows stays out.
5. There is one bar for every project. No skill separates one kind of project from another. What a repo does in its own way is read from that repo, and only `tinas-handoff` deals with the form of branches, commits and pull requests.
6. The examples come from one online bookshop that does not exist. Someone puts books in the cart, gets a discount for three or more, pays and sends one back. A real project as an example makes the reader think about that project and not about the rule.
7. An example follows the rules it stands next to.
8. The repo is public. Nothing from an employer, a client or a private conversation goes in, not even as an example.
9. The sources are named under Credits in the README, and the `CREDITS.md` of a skill says which idea came from which one. A new idea from someone else goes in there with the same commit. The text of a skill names no sources, because they do not help with the work.

## Conventions

- The folder, the `name` in the front matter and the row in the README are the same.
- The `description` says what the skill does and when to use it, because an agent decides with that text alone. It has no colon followed by a space, so it stays valid YAML without quotes.
- "tinas" is the person and "you" is the agent. Only the README says "I".
- The text follows `tinas-docs`, so plain words, short sentences and no em dashes.
- Details that only some tasks need go into `references/`.
- A link from one skill file to another names the file and not a section. An agent opens files, and VS Code reports a link with a section as a missing file. When the section matters, the sentence names it.

## Versions

The whole repo has one version. The `skills` CLI installs the last commit on `main` and ignores the version, so a merge reaches everyone right away. The version is for people. The changelog tells them what the agent does differently, and the tag is a way back.

- A change to a skill gets a changeset in the same commit. You write it, and tinas reads it together with the change. A typo, the README and this file need none.
- Patch makes a rule clearer or closes a small gap in a skill. Minor adds a skill, or a rule that changes how a task goes. Major turns a rule around, or renames or removes a skill. Before 1.0.0 that is a minor too.
- A release can have only patches, as long as the changelog tells people something they will notice. There is no hurry, because the CLI already installs every change from `main`.
- When a release is worth it, say so in your reply and name what is new. tinas makes it with `pnpm version-packages`, a commit and `pnpm changeset git-tag`.

## Left out on purpose

- Commits, pushes and pull requests by the agent as the normal case. A repo can allow them with one line, and it has to be that line, so that no other guide opens the door by accident. This repo does not have the line, and the ones in the README and in `tinas-handoff` are examples. `main`, merges and releases always belong to tinas.
- The customs of a single repo or a team. They belong in the guide of that repo or in a private skill on top of these, and both win over these skills.
- A chain of specs, tickets and status labels. A plan in the chat, where each step can be one commit, is enough.
- A file for the words of a project and a folder for its decisions. Both have a place in the guide of the repo, and one file gets read.
- A separate skill for each principle. A few principles in the main skill are always loaded and can be read in one go.
- A workflow that makes the release. It would need write access to the repo, and two commands do the same.
- A script that drives the app in every repo. A repo gets a new tool when tinas decides so.
- Playbooks that run for hours, several agents that build the same thing, and which model to use. That belongs to the tool and changes every few months.
- Documentation of tools such as Vue or Vite. The tools ship better and newer docs, and a copy here gets old.
- Tool choices that tinas does not make, such as nested `describe` blocks, snapshots for large outputs and git hooks. The repo shows what is used.
