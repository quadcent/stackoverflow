# CLAUDE.md

## Repository Purpose

This repository is a personal code-sample library backing Stack Overflow answers posted by [trungduc](https://stackoverflow.com/users/8798729/trungduc). It is **not a single application** — each branch is a self-contained code snippet or minimal project that corresponds to one Stack Overflow answer.

## Branch Convention

| Branch | Content |
|--------|---------|
| `master` | Readme only — no code |
| `<topic-or-question-slug>` | Runnable code sample for one SO answer |

When adding a new answer sample:
1. Branch off `master` (not another answer branch).
2. Name the branch after the technology or question topic (e.g. `swift-uikit-animation`, `react-useeffect-cleanup`).
3. Keep the branch focused: only include files required to demonstrate the answer.
4. The branch should be standalone — a reader who checks it out should be able to run or read the code without context from other branches.

## Working in This Repo

### Exploring an existing sample

```bash
git fetch --all
git branch -a          # list all answer branches
git checkout <branch>  # switch to the sample you want
```

### Adding a new sample

```bash
git checkout master
git checkout -b <new-branch-name>
# add your files
git add <files>
git commit -m "Add sample for: <brief description>"
git push -u origin <new-branch-name>
```

### No shared build system

Because each branch is independent there is no root-level `package.json`, `Makefile`, or test runner. Look at each branch individually for its own build instructions (if any).

## Conventions for AI Assistants

- **Do not add code to `master`.** The master branch intentionally has no code; keep it that way.
- **Work on isolated branches.** Every piece of code belongs on its own branch, not accumulated in master or in other answers' branches.
- **Minimal scope.** Answer branches should contain only what is needed to reproduce or demonstrate the answer — no extra dependencies, tooling, or boilerplate.
- **Commit messages.** Use the imperative mood and reference what SO question or topic the sample addresses (e.g. `"Add UICollectionView self-sizing cell example"`).
- **No cross-branch merges.** Branches represent independent answers and should never be merged into each other.
- **README per branch (optional).** If the sample requires explanation beyond the code itself, add a short `README.md` on that branch only.

## Repository Metadata

- **Owner:** trungduc (gnurtduc@gmail.com)
- **Created:** July 2018
- **Stack Overflow profile:** https://stackoverflow.com/users/8798729/trungduc
- **Remote:** quadcent/stackoverflow
