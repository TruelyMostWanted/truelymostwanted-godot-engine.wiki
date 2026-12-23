# Workflow: Feature Size

How big a feature is, so that you know what to expect before you read it.

<!-- toc: manual -->
<!-- toc -->
**Contents**

1\. [Why size matters](#1-why-size-matters)<br>
2\. [The sizes](#2-the-sizes)<br>
3\. [What counts?](#3-what-counts)<br>
4\. [Planned size and real size](#4-planned-size-and-real-size)
<!-- /toc -->


## 1. Why size matters

A feature is the sum of its tasks. Its size tells you early:

- **How much work it is:** few tasks or many.
- **How long the review takes.**
- **Whether it is really one feature,** or two that only share a name.

---

## 2. The sizes

| Size | Changed lines of code | Code files | What it means |
|---|---|---|---|
| ⚪ **XXS** | up to 250 | up to 10 | Tiny. |
| 🟣 **XS** | up to 500 | up to 20 | Very relaxed. |
| 🔵 **S** | up to 1000 | up to 40 | Relaxed. |
| 🟢 **M** | up to 2000 | up to 80 | **Just right.** |
| 🟡 **L** | up to 4000 | up to 160 | Still fine. |
| 🟠 **XL** | up to 8000 | up to 320 | Big: many tasks, a long review. |
| 🔴 **XXL** | up to 16000 | up to 640 | Very big: ask if it is really one feature. |
| ⚫ **XXXL** | more | more | Burnt: next time plan it as several features. |

- **Lines and files give two sizes.** The bigger one counts.
- **A big feature is never stopped.** Only its tasks have a limit: [Pull Request Size](Workflow-Pull-Request-Size#2-the-sizes).

---

## 3. What counts?

> [!IMPORTANT]
> **Only code files count**, exactly as for a pull request. The list: [What counts?](Workflow-Pull-Request-Size#3-what-counts)

Blank lines and lines with only a comment do not count.

---

## 4. Planned size and real size

- **Planned size:** the sum of all planned tasks.
- **Real size:** the finished feature, compared with the base branch it is merged into.

Both stand in the FEATURE and in its pull request: [Tasks as Branches or Commits](Workflow-Task-Commits#4-where-you-see-the-size).

---

**Part of:** [Agentic Workflows](Agentic-Workflows) · used by [Human in the Loop](Human-In-The-Loop) and [Full Agentic](Full-Agentic-Development)
