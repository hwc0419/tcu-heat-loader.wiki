# How to use Github

A practical guide for making changes to this project's code on GitHub, written for someone new to Git. This describes the actual workflow used on this project: small team (fewer than 10 collaborators), changes go through a feature branch and a pull request (PR) before landing on `main`.

## Why work this way instead of editing `main` directly?

`main` is the branch the deployed app is actually built from — anyone pulling this repo to set up a new RPi, or comparing against a known-good state, expects `main` to be working code. Working on a separate branch means your in-progress changes never put `main` in a broken state, and a pull request gives someone else (or you, later) a chance to review the diff before it becomes part of that shared history. With under 10 collaborators this doesn't need to be heavyweight — no required approvals, no CI gate — it's just enough process that a half-finished change never accidentally becomes what `main` looks like.

## First-time setup

```bash
git clone https://github.com/hwc0419/tcu-heat-loader/
cd tcu-heat-loader
git checkout -b dev-USER
```

Replace `USER` with your own name or GitHub handle (e.g. `dev-hwc0419`). This is now your personal working branch — `current_branch = dev-USER`.

## The actual change cycle

1. **Pull the latest `main` into your branch**, so you're working on top of whatever's most recently been merged, not a stale copy:
   ```bash
   git pull origin main
   ```
2. **Make your changes** on local — edit files in your usual editor (VS Code or similar).
3. **Stage, commit, and push**:
   ```bash
   git add .
   git commit -m "describe what changed and why"
   git push origin <current-branch>
   ```
   (`<current-branch>` is whatever branch you're actually on — `dev-USER` the first time, something else on later rounds — check with `git branch` if you're not sure.)
4. **Submit a Pull Request on GitHub.** Go to the repo page, GitHub will usually show a banner offering to open a PR from your just-pushed branch — click it, fill in a short description of what changed, and submit. This is the point where someone else can review the diff before it's merged into `main`.
5. **Start a new branch for your next round of work**, rather than waiting idle for the PR to be approved:
   ```bash
   git checkout main
   git checkout -b new-branch
   ```
   `current_branch` is now `new-branch`. Continue working — go back to step 1 (pull `main` again first, since it may have changed) and repeat the cycle on this new branch while the previous PR (`dev-USER`, or whatever you called it) sits waiting for approval.

This is how multiple PRs end up "in flight" at once — each on its own branch, each independently reviewable, each eventually merged into `main` on its own schedule, without blocking your own next round of work.

## Quick reference

| Step | Command |
|------|---------|
| Get the repo for the first time | `git clone https://github.com/hwc0419/tcu-heat-loader/` |
| Create your first working branch | `git checkout -b dev-USER` |
| Bring your branch up to date with `main` | `git pull origin main` |
| Stage all changed files | `git add .` |
| Commit staged changes | `git commit -m "message"` |
| Push your branch to GitHub | `git push origin <current-branch>` |
| Start a fresh branch for the next round | `git checkout main` then `git checkout -b new-branch` |
| Check which branch you're currently on | `git branch` (the one with `*` next to it) |

## Things that trip people up new to this

- **`git add .` stages everything changed in the current folder.** If you only meant to change one file but something else also got modified (e.g. by accidentally running the app, which can write logs or config), `git add .` will stage that too. `git status` before committing shows exactly what's about to be included — worth checking every time, not just when something feels off.
- **Committing doesn't push.** `git commit` only saves the change to your *local* copy of the branch. Nothing reaches GitHub, and nobody else can see it, until `git push`.
- **A PR doesn't require you to stop working.** Step 5 above exists specifically so you're not sitting idle waiting for review — start the next branch and keep going.
- **`git pull origin main` while you're on your own branch merges `main`'s latest commits *into* your branch**, it doesn't switch you onto `main`. If `main` has changed in a way that conflicts with your own edits, git will tell you there's a conflict to resolve by hand before the pull can complete — this is normal, not a sign something's broken.
- **Branch names matter for clarity, not function.** `dev-USER`, `new-branch`, `new-branch-2` are naming conventions used on this project so it's obvious whose work is where — git itself doesn't care what a branch is named, but consistent naming makes the repo's branch list make sense to everyone else.
