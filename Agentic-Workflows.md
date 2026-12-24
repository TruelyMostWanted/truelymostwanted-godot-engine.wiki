# Agentic Workflows

**Abstract.** AI agents build most of this engine. There are two ways to work with them. In both, a person approves the plan before anything is built. After that, either the person stays in every step, or the AI works alone. This page helps you choose.

---

<!-- toc: manual -->
<!-- toc -->
**Contents**

1\. [The two workflows](#1-the-two-workflows)<br>
2\. [Which one fits?](#2-which-one-fits)<br>
3\. [Foundations](#3-foundations)<br>
4\. [The price](#4-the-price)<br>
5\. [The same in both](#5-the-same-in-both)
<!-- /toc -->


## 1. The two workflows

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 20, "rankSpacing": 24, "padding": 6, "wrappingWidth": 220}}}%%
flowchart LR
    P["Feature planning"] --> G["🟪 APPROVE FEATURE"]
    G --> H["Human in the Loop<br>the person approves tasks, every<br>result, the feature and its completion"]
    G --> A["Full Agentic<br>the AI works alone<br>and reports at the end"]
    H & A --> D["Finished feature"]
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class P plan
    class A build
    class G,H person
    class D top
```

| | [Human in the Loop](Human-In-The-Loop) | [Full Agentic](Full-Agentic-Development) |
|---|---|---|
| **In one sentence** | The AI builds, you decide at every step. | You approve the plan, the AI delivers. |
| **Phases** | 4 | 2 |
| **Gates of the person** | 5 | 1, or 2 with [`AUTO_APPROVE_MERGES = false`](Full-Agentic-Development#334-optional-you-approve-every-merge) |
| **Planning** | 9 issues, decided together | 4 issues, you look at the pictures, the docs and the requirements |
| **Setting** | `WORKFLOW=HumanInTheLoop` | `WORKFLOW=FullAgentic` |
| **Who plans the tasks** | AI, you approve them | AI |
| **Who builds and checks** | Developers build, scripts check, you review every task | Developers build, scripts check |
| **When you review** | Before every merge | Whenever you like, also after the merge |

---

## 2. Which one fits?

| Take Human in the Loop when | Take Full Agentic when |
|---|---|
| the feature changes the core of the engine, for example a new `Variant` type | the feature stands on its own, for example a new node or resource |
| a mistake is hard to take back: file formats, saved games | a mistake is easy to take back |
| the look has to be tried out on the way | the MOCKUP shows every state |
| you want to know the code well | you want to use the result |

The project has a default, the setting `WORKFLOW`. In this engine it is Full Agentic. A single feature can choose differently: then it stands in its FEATURE issue. From Human in the Loop to Full Agentic it can change at any time: tasks and pull requests look the same in both. The other way, the plan may need more detail first.

---

## 3. Foundations

These pages count for both workflows. Look something up when you need it:

| Page | Answers |
|---|---|
| [Terms](Workflow-Terms) | What is a feature, a task, a gate? |
| [GitHub Rules](Workflow-GitHub-Rules) | How do we use issues, branches and pull requests? |
| [Pull Request Size](Workflow-Pull-Request-Size) | How big may a task be? |
| [Feature Size](Workflow-Feature-Size) | How big is a feature? |
| [The Team](Workflow-Team) | Who does what? |
| [Reading a Plan](Workflow-Reading-a-Plan) | What do I look at before I say yes? |
| [Questions and Decisions](Workflow-Questions-and-Decisions) | Where are my answers kept? |
| [Status and Reports](Workflow-Status-and-Reports) | What do the symbols of a report mean? |
| [AI Costs](Workflow-AI-Costs) | Why is reading expensive? |
| [Parameters and Limits](Workflow-Parameters) | Where is all of this controlled? What can I copy? |
| [The Load Guard](Workflow-Load-Guard) | What happens when the computer gets too busy? |

---

## 4. The price

| Human in the Loop | Full Agentic |
|---|---|
| The work waits for you at every gate. | You see mistakes only in the finished feature. |
| You review many small parts. | You know the code less well. |

---

## 5. The same in both

- **The plan comes first.** Nothing is built before APPROVE FEATURE.
- **Small steps.** One task is one issue and one pull request, [small enough to read](Workflow-Pull-Request-Size). A small feature is [one single task](Workflow-Pull-Request-Size#4-how-many-tasks-for-a-feature).
- **Nothing gets lost.** Every decision stands in its issue and on the [Action-Decision-Dashboard](Workflow-Questions-and-Decisions#2-the-action-decision-dashboard).
- **Only [locally green](How-To-Test-And-Check#two-kinds-of-green) work gets in.** Tests are never loosened.
- **A release is published only by the person.**

---

**What runs right now:** [Current Report](Current-Report)

**See also:** [Develop a feature from A to Z](How-To-Develop-A-Feature) for the technical steps · [Issue Symbols](Issue-Symbols) for all issue types and their forms
