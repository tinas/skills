# tinas-skills

## 0.1.1

### Patch Changes

- 29c98c4: The agent splits less and reuses more.
  
  - Code stays in the file that uses it until a second file needs it. A `constants/` folder is only for what several files share.
  - It improves something that almost fits instead of writing a second version. Two places that do the same job share it, and no longer wait for a third.
  - An object with another object inside gets one property per line.
  - After a long conversation was summarized, it reads the references again before it writes more code.

## 0.1.0

### Minor Changes

- 477aee2: The first set of skills.
