---
name: tinas-upgrade-deps
description: Update the dependencies of a repo in small, checked steps and leave them staged for tinas. Reads the changelogs, moves the code to new major versions and says what users of a package will notice. Use when tinas asks to update, upgrade or bump packages, tools or GitHub Actions, or to look at a Dependabot pull request.
metadata:
  author: Ahmet Tinastepe
---

# Upgrade dependencies

An update is finished when the repo uses the new version the way it is meant to be used, not when the install works.

## 1. Start clean

Look at `git status` and run the repo's checks before you touch anything. Otherwise nobody can tell what the update broke.

**Done when** the working tree is clean and the checks pass. If they do not, say so and stop.

## 2. See what is outdated

Use the tools of the repo, such as `vp outdated` or `pnpm outdated -r`, and read the guide for pinned versions. A pin usually has a reason. Keep it until that reason is gone.

Respect `minimumReleaseAge` and similar settings. Never go around them to get a version that came out today.

Sort the list into three groups.

1. **Patch and minor.** Update them together.
2. **Major.** One at a time, or together when they belong together, such as a framework and its plugin. A step from `0.3` to `0.4` belongs here too, because before 1.0.0 a breaking change only raises the second number.
3. **Not now.** A peer dependency does not allow it, a pin has a reason, or the project is no longer maintained.

**Done when** every outdated package is in one group, and each one in the third has its reason.

## 3. Read before you update

For each major version, read the changelog and the migration guide from the version you have to the one you want. Search the repo for what they mention.

Also look for what the new version makes unnecessary, such as a workaround, a patch or a small helper. Removing it is part of the update.

**Done when** you can name, for each major version, the places in this repo that have to change, or say that there are none.

## 4. Update

- With a pnpm catalog, change the version in `pnpm-workspace.yaml` and not in each package.
- Move the code to the new API. Do not silence a type error or a lint rule to get through.
- For GitHub Actions, pin the full commit SHA and keep the version in the comment.
- Remove duplicates from the lockfile with `vp dedupe` or `pnpm dedupe`.
- Run the repo's checks after each group. For a tool that changes the build, compare the built files as well.

Ask tinas before you go on when an update changes a peer range, raises the lowest supported Node or TypeScript version, changes what a package exports, or changes how an app looks or behaves.

**Done when** the checks pass after the last group, a search finds nothing of the old API, and the lockfile has only changes you can explain.

## 5. Hand it over

Use `tinas-handoff`, with one commit for each group. Then add:

1. What was updated, with old and new version, and for each major the one thing that matters here.
2. What people who use the package will notice, and whether it needs a changeset.
3. What stays behind and why.
4. What you could only check by reading.

For a Dependabot pull request, read the changelog in the same way and give a verdict. tinas merges it.
