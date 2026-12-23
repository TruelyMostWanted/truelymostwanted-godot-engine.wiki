# Workflow: Questions and Decisions

Where every answer is kept, so that nothing gets lost.

<!-- toc: manual -->
<!-- toc -->
**Contents**

1\. [The table in the FEATURE](#1-the-table-in-the-feature)<br>
2\. [The Action-Decision-Dashboard](#2-the-action-decision-dashboard)
<!-- /toc -->


## 1. The table in the FEATURE

**One table for every FEATURE**, from the first question to the last. It is a comment of the FEATURE:

- **New features:** the first comment, `DECISIONS ⚖️`.
- **Older features:** a later comment, linked at the top of the description.
- The description stays short. The table can grow as long as it has to.

| Question | Decision | Decided by |
|---|---|---|
| Can a listener stop an event? | No. Every listener hears it. | me, 2026-12-19 |
| Which name does the helper class get? | `PickerNumberField`, it stays internal. | the AI, 2026-12-19 |

*The rows are examples.*

- **Rows are never deleted.** A changed mind gets a new row that names the old one.
- **No answer yet?** The row says "open", with a recommendation.
- **Answers from a chat or a comment** are copied here at once. Only comments of the maintainer count, see [safety](Workflow-GitHub-Rules#7-safety-of-a-public-repository).
- **Rows a script asks for:** a changed existing test needs its reason here, and every difference between the built API and the class page stands here as an open question: [the checks](How-To-Test-And-Check#checks-that-guard-the-tests-and-the-plan).
- **All features together:** [Action-Decision-Dashboard](#2-the-action-decision-dashboard)

---

## 2. The Action-Decision-Dashboard

Every decision on one page: when, who, the question, the answer, the issue and the pull request.

- The newest come first. What was decided without you stands out in color.
- The issue is the record, the dashboard is the overview.
- It is a private page for you, not part of this wiki.

---

**Part of:** [Agentic Workflows](Agentic-Workflows) · used by [Human in the Loop](Human-In-The-Loop) and [Full Agentic](Full-Agentic-Development)
