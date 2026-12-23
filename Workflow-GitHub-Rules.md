# Workflow: GitHub Rules

How we use issues, branches and pull requests.

<!-- toc: manual -->
<!-- toc -->
**Contents**

1\. [The way of a feature](#1-the-way-of-a-feature)<br>
2\. [Issues](#2-issues)<br>
3\. [Branches](#3-branches)<br>
4\. [Pull requests](#4-pull-requests)<br>
5\. [What does the status of an issue say?](#5-what-does-the-status-of-an-issue-say)<br>
6\. [How the texts are written](#6-how-the-texts-are-written)
<!-- /toc -->


## 1. The way of a feature

An **issue** says what is wanted, a **branch** holds the work, a **pull request** shows what changed.

```mermaid
%%{init: {"gitGraph": {"mainBranchName": "main", "rotateCommitLabel": false}}}%%
gitGraph
    commit id: "last feature"
    branch "920-feature"
    commit id: "plan approved"
    branch "2101-code"
    commit id: "class"
    commit id: "tests"
    checkout "920-feature"
    merge "2101-code" id: "task 1 (squash)" type: HIGHLIGHT
    branch "2102-ui"
    commit id: "control"
    checkout "920-feature"
    merge "2102-ui" id: "task 2 (squash)" type: HIGHLIGHT
    checkout "main"
    merge "920-feature" id: "merge commit"
```

*`main` stands for our main branch `truely-godot-engine`. The task numbers are examples.*

---

## 2. Issues

- No work without an issue. All types and their forms: [Issue symbols](Issue-Symbols#in-issue-titles)
- The FEATURE is the parent. Its steps and tasks are sub-issues, in working order.
- Decisions go into the issue text. Comments are for talking. Only exception: [the four comments](Full-Agentic-Development#321-the-four-comments) in Full Agentic.
- A label shows the size of a task, from `merge-request: xs` to `merge-request: xxl`. The issue keeps the estimate, the pull request gets the real size.

---

## 3. Branches

- Name: `<issue number>-<kind>-<short name>`, for example `920-feature-date-time`.
- Every feature has a branch. Every task has its own, which starts from it.
- Only finished features reach the main branch.
- A feature branch always starts from the main branch `truely-godot-engine`, never from another feature branch.
- A feature branch is never deleted. A task branch is deleted after its merge.

---

## 4. Pull requests

- One task, one pull request, one topic. It links its issue.
- A task is **squashed** into the feature branch: one task, one commit.
- A finished feature gets a **merge commit**. So one command can take it back: `git revert -m 1 <merge commit>`.
- GitHub closes issues by itself only for the main branch. The AI closes the task issues.

---

## 5. What does the status of an issue say?

| Status | Meaning |
|---|---|
| `Backlog` | On hold. |
| `Todo` | Open, nobody works on it. |
| `In progress` | It is planned, built, tested or repaired. |
| `In review` | A gate waits for you. |
| `Done` | Closed. A feature only after its last gate. |

---

## 6. How the texts are written

- Short and direct, with one thread from top to bottom.
- Built with the [form of their type](Issue-Symbols#in-issue-titles). Pull requests have [a template](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/PULL_REQUEST_TEMPLATE.md) too.
- Titled `TYPE symbol Title`, for example `CODE 💻 Implement the resource class VideoCommand`.
- Something is open? It is asked, not hidden.

Whoever knows Godot should understand any issue without opening the code.

---

**Part of:** [Agentic Workflows](Agentic-Workflows) · used by [Human in the Loop](Human-In-The-Loop) and [Full Agentic](Full-Agentic-Development)
