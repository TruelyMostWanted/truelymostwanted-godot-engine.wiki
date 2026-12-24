# Workflow: Pull Request Size

How big a task may be, so that a person can really read it. A whole feature has its own sizes: [Feature Size](Workflow-Feature-Size). Where the size of a task is written down: [Tasks as Branches or Commits](Workflow-Task-Commits#4-where-you-see-the-size).

<!-- toc: manual -->
<!-- toc -->
**Contents**

1\. [Why size matters](#1-why-size-matters)<br>
2\. [The sizes](#2-the-sizes)<br>
3\. [What counts?](#3-what-counts)<br>
4\. [How many tasks for a feature?](#4-how-many-tasks-for-a-feature)<br>
5\. [More about the numbers](#5-more-about-the-numbers)
<!-- /toc -->


## 1. Why size matters

An AI reads 3000 lines at once. You do not. Small pull requests help everyone:

- **You** really read them.
- **Mistakes** are easier to find and to take back.
- **The agent** keeps its focus.
- **The planning** gets easier: sizes show whether one developer is enough.

---

## 2. The sizes

| Size | Changed lines of code | Code files | What it means |
|---|---|---|---|
| ⚪ **XXS** | up to 50 | up to 2 | Tiny. |
| 🟣 **XS** | up to 150 | up to 4 | Very relaxed. |
| 🔵 **S** | up to 250 | up to 8 | Relaxed. |
| 🟢 **M** | up to 500 | up to 12 | **Just right.** |
| 🟡 **L** | up to 800 | up to 18 | Still fine. |
| 🟠 **XL** | up to 1200 | up to 24 | Only with one sentence why it cannot be split. |
| 🔴 **XXL** | up to 2000 | up to 40 | Too big: split it. |
| ⚫ **XXXL** | more | more | Burnt: far too big. |

- **Planned:** at most 🟢 **M**, 500 lines. Code always grows a little.
- **While building:** at 800 lines or 18 code files the AI stops, and the task is split.
- **Lines and files give two sizes.** The bigger one counts.
- **One topic stays together.** Never cut in the middle of a thought to reach a number.

---

## 3. What counts?

> [!IMPORTANT]
> **Only code files count**, because only code has to be read line by line.

| Counts | Does not count |
|---|---|
| `.h`, `.cpp`, `.cs`, `.gd`, `.gdshader` | Resources and scenes: `.tres`, `.tscn` |
| Build and CI scripts: `SCsub`, `.py`, `.yml` | Images, music, sounds, 3D models, videos |
| Code inside a scene or resource | Unit tests, docs, generated files |

So a pull request with 30 images or 10 3D characters is still ⚪ **XXS**. You look at them and say yes or no.

---

## 4. How many tasks for a feature?

A small feature needs no list of tasks. One task does it all.

| Size of the feature | Lines of code, estimated | Tasks |
|---|---|---|
| ⚪ XXS, 🟣 XS, 🔵 S | up to 250 | **1** task that does everything: code, UI, tests, files |
| 🟢 M | up to 500 | **1**, or **2** when code and UI are clearly separate |
| 🟡 L | up to 800 | about **2 to 3** |
| 🟠 XL and above | more | split by area, each task at most 🟢 M |

- **From 🟡 L on** the numbers are guidance. The task planner decides by content.
- **Always a task of its own:** ART (new icons, models, sounds), and risky parts such as changes to the core of Godot.
- **One task may hold several kinds.** Its title and label are the kind with the most lines.
- **These are the sizes of a task** from the table above. The size label of a FEATURE has a wider scale: [Feature Size](Workflow-Feature-Size).

---

## 5. More about the numbers

- **Changed lines** are the added and the deleted ones together. Blank lines and lines with only a comment do not count.
- The `.h` and the `.cpp` of one class count as **one** file.
- Many files with only a few lines each: at most 🟠 **XL**, as long as the lines stay within 🟡 **L**.
- The sizes are based on [Pull Request Size](https://github.com/marketplace/pull-request-size). Our steps are more even, and we also count files.

---

**Part of:** [Agentic Workflows](Agentic-Workflows) · used by [Human in the Loop](Human-In-The-Loop) and [Full Agentic](Full-Agentic-Development)
