# Workflow: Status and Reports

How a report shows what is finished, what runs and what is red.

<!-- toc: manual -->
<!-- toc -->
**Contents**

1\. [The nine statuses](#1-the-nine-statuses)<br>
2\. [The form of a report](#2-the-form-of-a-report)<br>
3\. [An example](#3-an-example)<br>
4\. [The current report](#4-the-current-report)
<!-- /toc -->


## 1. The nine statuses

Every line of a report starts with one of these:

| Status | Issue | Pull request |
|---|---|---|
| `[DONE]✅` | Closed, the work is finished | |
| `[MERGED]🟪` | | Merged |
| `[FAILED]❌` | | Open, its checks are red |
| `[IN PROGRESS]🟨` | Open, with a branch or a pull request | |
| `[OPEN]🟩` | Open, not sorted into a plan yet | |
| `[DRAFT]📝` | | Open as a draft |
| `[PLANNED]🟦` | Open, no branch and no pull request yet | |
| `[REVIEW]👀` | | Open, ready to be checked |
| `[REJECTED]🟥` | Closed without a result | Closed without a merge |

---

## 2. The form of a report

**A tree:** the feature, below it its tasks, below each task its pull requests.

- **One line each:** status, kind, number, title. Kind, number and title are the link.
- **Three kinds:** `ISSUE`, `PR` and `TEST-PR`, a pull request in the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing).
- **The pull request of the whole feature** comes last, directly below the feature.

> [!IMPORTANT]
> **A merged task is not a merged feature.** Tasks go into the branch of the feature first. The feature is finished when its own line says `[DONE]✅`.

---

## 3. An example

- [IN PROGRESS]🟨 ISSUE #100 - FEATURE 📦 Add a countdown
  - [DONE]✅ ISSUE #101 - CODE 💻 Implement the class Countdown
    - [MERGED]🟪 PR #104 - Add the class Countdown
  - [IN PROGRESS]🟨 ISSUE #102 - UI/UX 🎨 Implement the control CountdownLabel
    - [REJECTED]🟥 PR #105 - Add CountdownLabel as a window
    - [FAILED]❌ PR #106 - Add CountdownLabel
  - [PLANNED]🟦 ISSUE #103 - FILES 📁 Create the test project of the countdown

*The feature and its numbers are invented.*

---

## 4. The current report

[Current Report](Current-Report) shows the version that is being built, in this form. Below the tree it says what is red or not tested, what the AI decided alone, and which questions are open.

---

**Part of:** [Agentic Workflows](Agentic-Workflows) · used by [Human in the Loop](Human-In-The-Loop) and [Full Agentic](Full-Agentic-Development) · **See also:** [Issue Symbols](Issue-Symbols)
