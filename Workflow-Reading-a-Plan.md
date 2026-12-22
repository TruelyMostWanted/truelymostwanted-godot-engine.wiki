# Workflow: Reading a Plan

What to look at before you say yes, and how a good plan is cut.

<!-- toc: manual -->
<!-- toc -->
**Contents**

1\. [How to read a plan](#1-how-to-read-a-plan)<br>
2\. [Why numbered requirements?](#2-why-numbered-requirements)<br>
3\. [How big should a feature be?](#3-how-big-should-a-feature-be)
<!-- /toc -->


## 1. How to read a plan

APPROVE FEATURE links everything. Three looks are enough, in this order:

| Look at | Ask yourself |
|---|---|
| **1. MOCKUP** | Can I picture it? |
| **2. DOCS**, with the class pages | Do I want to use it like this? |
| **3. REQUIREMENTS** | Is something missing or wrong? |

---

## 2. Why numbered requirements?

`REQ-1`, `REQ-2` and so on. Each can be proven, for example "`from_hours(4)` shows 4 hours in the inspector".

- **Tests take their values from here** and from the docs, never from the code. Otherwise they only prove that the code does what it does.
- **Tasks, review and playtest use the same numbers.** So nothing is forgotten.
- **A wrong value here gets built.** That is why you should read them.

| REQ | What must be true | Proof |
|---|---|---|
| REQ-1 | Cancelling a save leaves the old file unchanged | unit test |
| REQ-2 | Loading a large file shows its progress | playtest |

They say **what** the feature must do. The concept says **how**.

---

## 3. How big should a feature be?

**One thing that people can use on its own.**

| Sign | Example | Result |
|---|---|---|
| It needs an "and" to explain it | "Plays videos one after another **and** blends between them" | Two features |
| People would use one part alone | Audio commands without an audio playlist | Two features |
| One thing, but more than about 6 tasks | A very large editor | One epic, split into features |

**Do not split** when a part is of no use alone. A data type and its own control stay one feature.

---

**Part of:** [Agentic Workflows](Agentic-Workflows) · used by [Human in the Loop](Agentic-AI-Workflow) and [Full Agentic](Full-Agentic-Development)
