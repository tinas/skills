---
name: tinas-docs
description: Write text that people read next to the code, in plain English, such as a README, a guide or tutorial, JSDoc, a changeset, CONTRIBUTING, CLAUDE.md or a note about a decision. Use when tinas asks to write, shorten or review docs, when a public API changes and its docs have to follow, or when text sounds stiff, long or generated.
metadata:
  author: Ahmet Tinastepe
---

# Docs

Write for a developer who reads English as a second language and wants to get on with their work. If they have to read a sentence twice, it is not finished.

Change docs when tinas asks for it or when the behaviour they describe changes. Do not add a new document, or rewrite one, on your own.

## Sentences

- Plain words and short sentences, one idea in each. Write "use", not "utilize".
- Active voice, present tense. Say what the software does, not how it feels.
- One name per thing, the same as in the code. Write the real name of a file, a command or an option, not a description of it.
- Put the condition before the step, as in "If the form has errors, show them first". Otherwise the reader has already done the step.
- Every "it" and "this" points at one clear thing. If it could be two, repeat the name.
- Be specific. Write "a renamed column breaks the export", not "changes can cause problems".
- No em dashes. Few semicolons. A colon only before a list or a code block.
- No words that sell, such as "powerful", "seamless", "blazing fast" or "simply". No question as a heading. No closing sentence that repeats the text.
- Describe what is true today. "No longer", "now" and "instead of" belong in a changelog.
- Cut everything that would also be true in the docs of another project.

## What sounds generated

Rewrite a sentence that has one of these:

- an ending that adds nothing, such as "ensuring a smooth experience"
- "not just this, but also that", or three points because three sounds complete
- a big word for a simple thing, such as "crucial", "robust", "leverage" or "landscape"
- an image where a plain word exists
- a bold label whose sentence says the same again
- "it is important to note", or two words of doubt in one sentence

## One page, one purpose

A page either teaches a beginner step by step, helps with one task, lists facts to look up, or explains why something is the way it is. Do not mix them. Link from one to the other.

## A guide page

- Start with the problem the reader has, then show the solution.
- Headings name a task, such as "Show an error after a failed submit", not a feature.
- Write in short paragraphs. Use a list for steps or real lists, not to break up a text.
- Tell one everyday story through the whole page and let it grow. Someone puts a book in the cart, gets a discount, pays and sends one back. A new term appears when the story needs it, not before.
- Every code block can be copied and works. Run it before you hand it over.
- Say something once. Put side facts in a tip and leave out what the reader does not need for this task.
- Link to the API reference for options and members, do not list them.
- Do not compare with other libraries by name.

## A README

A README says in a few sentences what the project does and for whom, shows the smallest useful example when that helps, and links to the docs. Badges, contributing and license are one line each.

## Comments in code

The default is none. The [readability reference](../tinas/references/readability.md) of the `tinas` skill says when one stays. The public API of a package gets short JSDoc, as described in the [libraries reference](../tinas/references/libraries.md).

## A changeset

Write for the person who upgrades. The first sentence says what they can do now or what was wrong before, not how it was built. A breaking change shows the code before and after.

## CONTRIBUTING.md

Only what a contributor needs, which is how to set up the repo, how to name things and what a pull request must have. Be friendly and short. Internal decisions and release steps do not belong here.

## CLAUDE.md

The guide holds what the code cannot show. If someone can see it by opening a file, leave it out, because it will be wrong after the next change.

- A few sentences on what the project is and how its parts relate.
- The words of the project, when they are not obvious. Each has one meaning, in one sentence, and the words that people should not use for it.
- The design rules that every change must respect.
- The conventions a reviewer holds the code to and that no tool checks.
- Decisions and traps, close to the package they belong to.
- **Left out on purpose**, with the reason, so nobody builds it again.
- **Open work** that was postponed.

Write a decision down when it is hard to take back, when it would surprise the next reader and when there was a real other option. If one of the three is missing, leave it out.

A decision takes one or two sentences. Say what the code does and why, and name the test that protects it in quotes with its file. Do not tell the discussion, the date or what an earlier version did.

> A sold out book stays in the cart, because people wonder where it went when it disappears. Guarded by "a sold out book stays in the cart" in `cart.test.ts`.

This is the only place in a repo where you may write for an agent, and a person should still enjoy reading it.

## Before you finish

Read it once from the top as someone who has never seen the project. Remove every sentence whose absence nobody would notice.
