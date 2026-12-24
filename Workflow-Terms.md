# Workflow: Terms

The words used on all workflow pages.

<!-- toc: manual -->
<!-- toc -->
**Contents**

1\. [Words you need](#1-words-you-need)<br>
2\. [How the issues are nested](#2-how-the-issues-are-nested)<br>
3\. [What is an epic?](#3-what-is-an-epic)
<!-- /toc -->


## 1. Words you need

| Word | Meaning |
|---|---|
| **Epic** | One big thing, split into at least two features, for example [playing MIDI files](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/930). More in [chapter 3](#3-what-is-an-epic). |
| **Feature** | Something a user can do afterwards, for example pick a date. |
| **Task** | One part of a feature, or a whole small feature: one issue, one pull request (GitLab: merge request). |
| **Pull request** | The changes of one task, line by line. |
| **Agent** | An AI with one job. It knows only what it reads. |
| **Phase** | One part of the way, with one job. |
| **Gate** | The work waits for your yes. Shown in 🟪. |
| **Locally green** | The common build with its tests and playtests is green. Enough to merge a feature. [More](How-To-Test-And-Check#two-kinds-of-green) |
| **CI green** | The pipeline of exactly that commit is green on every platform that has a runner. Needed for a release. [More](How-To-Test-And-Check#two-kinds-of-green) |
| **`AUTO_APPROVE_MERGES`** | `true`: the AI merges a finished feature itself. `false`: it waits for your yes. [More](Full-Agentic-Development#334-optional-you-approve-every-merge) |
| **Test guard** | A script that stops a merge when an existing test was changed or loosened without a reason. [More](How-To-Test-And-Check#checks-that-guard-the-tests-and-the-plan) |

---

## 2. How the issues are nested

| Level | What it is | Done when |
|---|---|---|
| **Tracker** | One version with its goal, date and features. | All its features are closed. |
| **Epic**, only when needed | One big thing, split into at least two features. | All its features are closed. |
| **Feature** | One goal, useful on its own. | All its issues are closed. |
| **Task** | One small part, one pull request. | The pull request is merged. |

On GitLab, sub-issues are called child items.

---

## 3. What is an epic?

- It holds only features, at least two. Never tasks or pull requests.
- It plans roughly: the goal, a BRAINSTORM 🧠 and the features in order. Each feature is then planned on its own.
- Every feature is useful alone. The first one is the smallest useful version.
- The playtest of the last feature checks how all of them work together.
- There is no epic inside an epic.

The AI proposes a split as soon as it notices one. You decide. The earlier, the cheaper.

---

**Part of:** [Agentic Workflows](Agentic-Workflows) · used by [Human in the Loop](Human-In-The-Loop) and [Full Agentic](Full-Agentic-Development)
