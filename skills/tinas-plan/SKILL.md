---
name: tinas-plan
description: Agree on the shape of something before building it. Look up the facts, show how the result will be used, ask only the decisions that are open and split the work into steps that can be checked. Use for a new API, module or package, a larger refactor or migration, a choice between approaches, or when tinas asks "how should we do this" or wants to think an idea through.
metadata:
  author: Ahmet Tinastepe
---

# Plan

The goal is a yes to something tinas has seen, not to a description of it. No code goes into the repo before that yes.

## 1. Find the facts yourself

Read the code, the installed library and its docs before you ask anything. A question that the repo can answer is not a question for tinas. When reading does not settle it, try the awkward case in a small script outside the repo.

Look for something that already does part of the job, in the repo and on the screen the work is about. If there is one, start with it.

Use the words of the project. When one word means two things, such as "order" for the cart and for the paid purchase, settle it now, because every name in the code follows from it. When what tinas says and what the code does are different, say so and ask which one is right.

**Done when** every question that is left is one that only tinas can answer, and you can name the file, the docs or the try-out behind each fact.

## 2. Question the need

Say in one sentence what a user can do afterwards that they cannot do now. If you cannot, say so. "We do not need this" is a good result of a plan.

Many problems have a name and were solved before, sometimes in another field. Use that name, look at how good solutions work, and tell tinas what an expert would check here that the request does not mention.

When it is a patch on a shape that no longer fits, say what the shape would be if it were built today, and what it costs to get there.

**Done when** you have the sentence about the user, or have told tinas that there is none.

## 3. Show how it is used

Write the code that calls it, as a real user would write it. Show the normal case, the smallest case and the one awkward case you are worried about. The [design reference](../tinas/references/design.md) of the `tinas` skill helps with the shape behind it.

```ts
const { open, close } = useDialog(OrderDialog)

open({ orderId: 42 })
```

For a screen, describe what the person sees and clicks, in order, including loading, empty and failed.

Then test the idea on a concrete case that could break it. "Someone pays with the discount and sends one book back. Do they keep it?"

If the example needs a long explanation, change the design and not the explanation.

**Done when** all three cases are written down and the concrete case has an answer.

## 4. Compare only real options

Before a choice that is hard to take back, sketch a second shape that is really different, because the first idea is rarely compared with anything. Take the one where every fact has one owner, each thing is done in one way and the caller has to know the least.

When two ways are both sensible, show the same example in both. Say which one you would take, what you give up with it, and which one is easier to maintain in a year. Leave out options you would never pick.

When an experiment can decide it, do the experiment instead of asking. If it is about look or feel, build two or three quick versions in a temporary folder with a switch between them, and let tinas click through them. This code is thrown away.

**Done when** each choice has one recommendation and you can name what tinas gives up with it.

## 5. Ask what is left

- Ask a question only when the decision belongs to tinas and the answer would change the design. That is mostly behaviour, the names of public things, scope and trade-offs. For the rest, choose and name your choice in the plan.
- Ask everything that can be answered now in one round. A question that depends on another answer waits for the next round.
- Put your recommendation first and give each option one concrete consequence. Word the question so that "yes" takes your recommendation.
- Use the question tool if your agent has one.
- A short or half answer is still an answer. Say how you understood it and continue.

**Done when** every open decision is answered, asked with your recommendation, or made by you and named in the plan.

## 6. Split the work

A step goes the whole way, from what a person sees to where it is stored, so that it can be shown and checked on its own. "The cart shows the discount for three books" is a step. "Write all the types" is not.

When today's code makes the change hard, the first step only makes it easy. After that, begin with the step you know least about, so a surprise comes early. For a refactor or a migration, `tinas-refactor` has the order of the steps.

**Done when** each step names its result and the check that shows it, and fits into one commit.

## Result

Reply with these, as short as the topic allows. Leave out a part that has nothing to say.

1. What it does for the user, in one sentence.
2. The usage example.
3. The decisions, with the reason for each in a sentence.
4. What you leave out on purpose.
5. The steps.
6. The questions that are left, each with your recommendation.

After the yes, build what was agreed. If you find out on the way that the plan is wrong, stop and say so.
