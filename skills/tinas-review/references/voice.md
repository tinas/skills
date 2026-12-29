# Voice

How a review comment by tinas sounds. The examples come from an online shop.

## Shape

- English, one or two sentences, around twenty words. Above forty words it usually makes two points, so keep the stronger one.
- First what we can do or what goes wrong, then one reason.
- "We", almost never "you". The code is the subject, not the author.
- Natural and direct, with contractions. No stiff phrases such as "it would be more appropriate to".
- Show the code. A small exact suggestion is better than a paragraph. When it speaks for itself, such as a rename or a removed line, the label and the suggestion are enough.
- Use a `suggestion` block only when it replaces exactly those lines and works without another change. Otherwise use a normal code block.
- When two comments only work together, say so in the first one. When their code would change the same lines, show it once, in the first one.
- When behaviour or structure changes, always give the reason. The reason is what keeps the comment from coming back next time.

## Openers

| When | How |
| --- | --- |
| There is a better way | "We can use …", "Instead of …, we can …" |
| It may not be needed | "Why do we need …?", "We don't need …, since …" |
| It is a bug | What happens, such as "When two people edit the same order, …" |
| You are not sure | "Is there a reason for …?", "I might be missing something, but …" |
| There are two good ways | Name both, then "I'd prefer …. What do you think?" |

A question is a real question. If the author has a good reason, accept it.

## Labels

- **No label** for bugs, a structure that will lead to one, real questions and everything else that should change before the merge, such as a missing test for a line that matters or a function that nobody calls.
- **`FYI:`** for a convention, a structural preference, a name that misleads or something useful to know about a library.
- **`Nit:`** for names that could be a little better, formatting and small simplifications that are fine to skip.

A bug never gets `FYI:` or `Nit:`, because then it reads as optional.

## Examples

A bug:

> When two people edit the same order, the second save overwrites the first without a warning. Can we send the version along with the request?

Not needed:

> Nit: we can read `order.total` directly, this computed only renames it.

> Why do we need this wrapper `div`?

Wrong place:

> The dialog should decide how wide it is, not the form inside it. Otherwise we can't use the same form on a page.

Name:

> FYI: `loadCart` also empties the old cart. We could call it `replaceCart`, so that isn't a surprise.

Structure:

> The cart is now in the store and in the query, so the two can disagree after an update. We can read it from the query and drop the store.

## To a contributor

Someone gave their free time to help. Thank them once, in a few words, and say clearly what is missing until the merge. If you would rather make a small fix yourself, say so. If the change does not fit the package, say it early, with the reason and a way to solve it on their side.

## The review text

Usually empty. When a big change is good, one short warm line with an emoji, such as "Great work, this reads really well 🚀". When only a part is reviewed, say which part and what has to be clear before you go on.

## Avoid

- Severity tags, numbered findings and headings inside a comment.
- "Consider …", "This could potentially …" and a summary of what the change does.
- Praise in every comment.
- Proving the point. State what you see and one reason, and leave out the tour through the library.
- Em dashes.
