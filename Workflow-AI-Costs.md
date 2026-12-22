# Workflow: AI Costs

Why reading is expensive, and what we do about it.

<!-- toc: manual -->
<!-- toc -->
**Contents**

1\. [What makes an AI expensive](#1-what-makes-an-ai-expensive)<br>
2\. [A fresh agent for a fresh task](#2-a-fresh-agent-for-a-fresh-task)
<!-- /toc -->


## 1. What makes an AI expensive

**Reading, not writing.** With every step an AI goes through its whole memory again. On the day we measured, reading was about three quarters of the cost of our agents.

- **Fresh agents** take over before the memory gets long.
- **One complete text** per agent, instead of ten pages to search.
- **Scripts** count, compile and compare. Agents do not.

---

## 2. A fresh agent for a fresh task

- A developer reads only its task and the code, not the whole plan.
- It takes the next task only while its memory is small. Then [a fresh one](#1-what-makes-an-ai-expensive) takes over.
- Several features can run at the same time, each on its own branch.

---

**Part of:** [Agentic Workflows](Agentic-Workflows) · used by [Human in the Loop](Agentic-AI-Workflow) and [Full Agentic](Full-Agentic-Development)
