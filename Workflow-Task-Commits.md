# Workflow: Tasks as Branches or Commits

<!-- no version box -->
The parameter `FEATURE_TASKS_AS` decides how the tasks of a feature reach its feature branch. Both ways end the same: one commit per task on the feature branch, and one merge of the feature into the base.

<!-- toc: numbered -->

<!-- toc -->
**Contents**

1\. [The two ways](#1-the-two-ways)<br>
2\. [Where to set it](#2-where-to-set-it)<br>
3\. [One commit per task](#3-one-commit-per-task)<br>
4\. [Where you see the size](#4-where-you-see-the-size)<br>
&emsp;4.1\. [In the task issue](#41-in-the-task-issue)<br>
&emsp;4.2\. [In the FEATURE](#42-in-the-feature)<br>
&emsp;4.3\. [In the pull request of the feature](#43-in-the-pull-request-of-the-feature)
<!-- /toc -->

## 1. The two ways

| | `Branches` (default) | `Commits` |
|---|---|---|
| Per task on the platform | a branch and a pull request, squashed into the feature branch, the branch deleted | nothing: one commit `<title> (#<task>)` on the feature branch |
| Pull requests of a feature with N tasks | N + 1 | 1, opened as a draft with the first task |
| Where a task is built | own worktree, own branch | the worktree of the feature; a BUGFIX too |
| Several developers at once | each an own branch, pushed | each a local branch that is never pushed, put onto the feature branch as one commit, one after another |
| Check before the task counts | `integrate/check-task.sh`, GREEN for exactly this commit | the same; RED = nothing is pushed |
| Script that finishes a task | `tasks/merge.sh` | `tasks/finish.sh` (`tasks/merge.sh` hands over to it) |
| Review of a task in Human in the Loop | the pull request of the task | the commit of the task in the pull request of the feature; the task closes when REVIEW TASK PR is ticked |

---

## 2. Where to set it

> [!NOTE]
> **This engine is set to `Commits`** since 24 December 2026. It holds for every feature that is not begun yet. Features that were begun before end with task branches.

- For the project: `FEATURE_TASKS_AS = Commits` in section `[PROJECT]` of [`.agents/project.ini`](Workflow-Parameters#31-project).
- For one feature: the line `- Tasks as: Commits` (or `Branches`) at the top of the FEATURE, beside `- Workflow:`. It wins over the project.
- A feature that was begun keeps its way. The first task of a feature that starts with `Commits` writes the line into the FEATURE; a feature with a finished task and no line goes on with `Branches`, whatever the project says later.

---

## 3. One commit per task

In `Commits` a developer may commit as often as it likes while it builds; none of these commits is pushed. When the task is finished and its check is green, all its unpushed commits become ONE commit `<title> (#<task>)`, and only that one is pushed.

- Only commits of this task are joined. A merge commit or a commit of another task in between stops the script; nothing is joined.
- Nothing that is pushed is ever rewritten, and nothing is pushed by force. The old commits are kept in a local ref until the push is through.
- A later fix is a new commit with the same subject. Usually it is a BUGFIX task with its own issue.
- A worktree with unpushed commits of an unfinished task is never torn down.

---

## 4. Where you see the size

One label `size: <class>` stands on every task and every feature: it is the estimate and is never removed or changed afterwards. A task that was estimated as L and turned out as M keeps the label L; the M stands in the table of the pull request. The label of a pull request is its real size.

| Size | Label | Task: lines of code / code files | Feature: lines of code / code files |
|---|---|---|---|
| ⚪ XXS | `size: xxs` | up to 50 / 2 | up to 250 / 10 |
| 🟣 XS | `size: xs` | up to 150 / 4 | up to 500 / 20 |
| 🔵 S | `size: s` | up to 250 / 8 | up to 1000 / 40 |
| 🟢 M | `size: m` | up to 500 / 12 | up to 2000 / 80 |
| 🟡 L | `size: l` | up to 800 / 18 | up to 4000 / 160 |
| 🟠 XL | `size: xl` | up to 1200 / 24 | up to 8000 / 320 |
| 🔴 XXL | `size: xxl` | up to 2000 / 40 | up to 16000 / 640 |
| ⚫ XXXL | `size: xxxl` | more | more |

- The higher class of lines and files counts. A task still stops above L (800 lines of code or 18 code files) and is split. Nothing stops at a big feature. What each size means: [Pull Request Size](Workflow-Pull-Request-Size#2-the-sizes) and [Feature Size](Workflow-Feature-Size#2-the-sizes).
- **What counts,** for tasks and features alike: only code files (no tests, docs, class XML, SVG, generated or third-party files; `.h` and `.cpp` of one class are one file), and in them only changed lines of code. Blank lines and lines that are only a comment do not count.
- **Planned size of a task:** set when the tasks are planned. **Real:** each commit of the task against its parent.
- **Planned size of a feature:** the planned sizes of its tasks added up. **Real:** the whole pull request of the feature against the base.

### 4.1. In the task issue

Section `## Rounds` of the body, never a comment: one row per commit, the total below.

| Round | Planned | Real | Lines | Files | Commit |
|---|---|---|---|---|---|
| Build | M | S | 160 | 1 | link |
| Fix 1 | | XXS | 30 | 1 | link |
| **Total** | M | S | 190 | 1 | 2 commits |

### 4.2. In the FEATURE

Section `## Size` of the body.

| What | Size | Lines | Code files |
|---|---|---|---|
| Planned (3 of 3 tasks with a size) | S | about 900 | |
| Real (the feature branch against the base) | XS | 261 | 7 |

### 4.3. In the pull request of the feature

Section `## Task sizes`: one line for the whole feature, then one row per commit in working order. A row never holds two commits. Expected is the size label of the task issue. Measured, lines of code and code files belong to exactly this commit. A later commit of the same task and a task without an estimate have `–` under Expected.

Feature: 🔵 S → 🟣 XS (planned about 900 lines, 3 of 3 tasks with a size; real 261 lines, 7 code files)

| Expected | Measured | Task Issue | Commit | Lines of Code | Code Files |
|---|---|---|---|---|---|
| 🟢 M | 🔵 S | #31 | 1a2b3c4d | 160 | 1 |
| 🟣 XS | ⚪ XXS | #32 | 5e6f7a8b | 30 | 2 |
| – | ⚪ XXS | #31 | 9c0d1e2f | 30 | 1 |

Task issue and commit are links. The sums of the whole feature stand in the line above the table. With `Branches` the table is the same; the commit is the squash commit of the task on the feature branch.

---

**Part of:** [Agentic Workflows](Agentic-Workflows) · used by [Human in the Loop](Human-In-The-Loop) and [Full Agentic](Full-Agentic-Development)
