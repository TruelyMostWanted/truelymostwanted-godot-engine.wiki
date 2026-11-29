# Go Fork Yourself!

No offense meant: this is the friendliest way to start with your own Godot. A **fork** is your own copy of the Godot repository on GitHub. You change it as you like, and you can still pull every new Godot update into it.

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Words you need](#words-you-need)<br>
3\. [Step 1: Tools (once)](#step-1-tools-once)<br>
4\. [Step 2a: Fork Godot (your first fork)](#step-2a-fork-godot-your-first-fork)<br>
5\. [Step 2b: You already have a fork? Make a copy](#step-2b-you-already-have-a-fork-make-a-copy)<br>
6\. [Step 3: Clone (if you didn't use `--clone`)](#step-3-clone-if-you-didnt-use---clone)<br>
7\. [Step 4: Lock upstream](#step-4-lock-upstream)<br>
8\. [Step 5: Pull Godot updates](#step-5-pull-godot-updates)<br>
9\. [Watch out](#watch-out)<br>
10\. [What next?](#what-next)<br>
11\. [Checklist](#checklist)
<!-- /toc -->

## At a glance
1. Install Git and the GitHub CLI, log in.
2. Fork Godot (or, if you already have a fork, make a copy).
3. Clone it to your computer.
4. Connect Godot as `upstream`, lock pushing to it.
5. Pull Godot updates whenever you like.

## Words you need
| Word | Means |
|---|---|
| **Repository** (repo) | A project folder with its whole history, on GitHub or on your disk. |
| **Fork** | Your copy of someone else's repo on GitHub, still linked to the original. |
| **Clone** | A copy of a repo on your computer. |
| **`origin`** | The remote that points to **your** repo. You push here. |
| **`upstream`** | The remote that points to the **original** (Godot). You only pull from here. |

## Step 1: Tools (once)
- [Git](https://git-scm.com/downloads) and the [GitHub CLI](https://cli.github.com/) (`gh`):

| OS | Install |
|---|---|
| Windows (PowerShell) | `winget install Git.Git GitHub.cli` |
| Linux (Debian/Ubuntu; else your package manager) | `sudo apt install git gh` |
| macOS | `brew install git gh` |

- Log in once (same on all systems):
```bash
gh auth login
```
- Windows only: also run `git config --global core.longpaths true` (Godot has long paths).
- Everything below is the same on Windows, Linux and macOS.

## Step 2a: Fork Godot (your first fork)
**In the browser:** open [github.com/godotengine/godot](https://github.com/godotengine/godot) → **Fork** (top right) → **Create fork**.

**Or with the CLI**, fork and clone in one go:
```bash
gh repo fork godotengine/godot --fork-name my-godot --clone
```
- `--fork-name`: the name of your copy (default: `godot`).
- `--clone` also downloads it and sets `origin` (your fork) and `upstream` (Godot) for you. Then go on with [step 4](#step-4-lock-upstream).

## Step 2b: You already have a fork? Make a copy
GitHub allows **one fork per account** of the same repository family. If you already forked Godot (or a fork of Godot, like this engine), a second fork is refused. Two ways out:

**A copy in your account** (no fork link):
```bash
gh repo create <your-name>/my-godot --public
git clone https://github.com/godotengine/godot.git my-godot
cd my-godot
git remote rename origin upstream
git remote add origin https://github.com/<your-name>/my-godot.git
git push -u origin master
```
- Works like a fork for you: same history, same updates from `upstream`.
- What you lose: no "forked from" label, no **Sync fork** button, and no pull requests from it to Godot.

**A real fork in an organization:** every organization may have its own fork. Create a free one (**Settings → Organizations → New organization**), then:
```bash
gh repo fork godotengine/godot --org <your-org> --fork-name my-godot --clone
```

## Step 3: Clone (if you didn't use `--clone`)
```bash
git clone https://github.com/<your-name>/my-godot.git
cd my-godot
git remote add upstream https://github.com/godotengine/godot.git
```
- Check: `git remote -v` shows `origin` (yours) and `upstream` (Godot).
- First download: about 1.5 GB. Get a coffee.

## Step 4: Lock upstream
You never push to Godot by accident if you lock it:
```bash
git remote set-url --push upstream DISABLED
```
- Now `git push upstream` fails, `git fetch upstream` still works.

## Step 5: Pull Godot updates
Keep `master` as a clean copy of Godot, and do your own work on your own branch:
```bash
git switch master
git fetch upstream
git merge --ff-only upstream/master   # master = Godot again
git push origin master

git switch my-engine                  # your branch
git merge master                      # bring the update into your work
```
- `--ff-only` fails if you committed on `master` by mistake: that's the point. Your work belongs on your branch.
- Conflicts in the second merge? Fix the marked files, `git add`, `git commit`. Tips: [How to sync with Godot](How-To-Sync-With-Godot).
- On GitHub, a real fork also has a **Sync fork** button for `master`.

## Watch out
- **Never commit on `master`.** It stays a pure copy of Godot, so updates are a clean fast-forward.
- **Small changes, own files:** the less you change in Godot's own files, the fewer conflicts on each update. Mark your changes with `// Fork: ...`.
- **Don't touch `version.py`.** It changes with every Godot update and would conflict every time.
- **Pull often.** Ten small updates are easier than one huge one.

## What next?
- Build it: [How to build locally](How-To-Build-Locally).
- Change it: [How to develop a feature](How-To-Develop-A-Feature).
- Want this engine instead of plain Godot? Clone [truelymostwanted-godot-engine](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine) the same way (step 2a or 2b) and use branch `truely-godot-engine`.

## Checklist
- [ ] `git remote -v` shows `origin` (yours) and `upstream` (Godot, push `DISABLED`).
- [ ] `master` equals `upstream/master`.
- [ ] Your work is on your own branch.
- [ ] A Godot update came in with fetch + merge.
