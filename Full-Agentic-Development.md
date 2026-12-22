# Agentic AI Workflow: Full Agentic Development

> [!NOTE]
> **Draft.** This workflow is a proposal and not in use yet.

**Abstract.** Strong AI models can plan, build and check a whole feature alone. This page describes a workflow that lets them. The person still decides **what** is built: every feature is planned together, on paper, and nothing starts before the person approves it. From then on the AI works alone. It cuts the feature into tasks, builds them, tests them and merges them. Everything it does stays in small issues and pull requests, so the person can look it up, review it and complain at any time.

<!-- toc -->
**Contents**

1\. [Two workflows](#two-workflows)<br>
&emsp;1.1\. [Which one fits?](#which-one-fits)<br>
2\. [At a glance](#at-a-glance)<br>
3\. [Phase 1: feature planning](#phase-1-feature-planning)<br>
4\. [Phase 2: autonomous delivery](#phase-2-autonomous-delivery)<br>
&emsp;4.1\. [One agent, one feature](#one-agent-one-feature)<br>
&emsp;4.2\. [Why a second look?](#why-a-second-look)<br>
&emsp;4.3\. [One build for several features](#one-build-for-several-features)<br>
&emsp;4.4\. [How big should a pull request be?](#how-big-should-a-pull-request-be)<br>
5\. [What the AI may decide](#what-the-ai-may-decide)<br>
6\. [Reviewing afterwards](#reviewing-afterwards)<br>
7\. [The price](#the-price)
<!-- /toc -->

## Two workflows

This page has a sister: [Human in the Loop](Agentic-AI-Workflow). Both plan a feature in the same way. They differ in what happens after the plan.

| | [Human in the Loop](Agentic-AI-Workflow) | Full Agentic Development |
|---|---|---|
| **Phases** | 6 | 2 |
| **Gates of the person** | 4 | 1: APPROVE FEATURE |
| **Who plans the tasks** | AI, the person approves them | AI |
| **Who builds and checks** | Different agents, task by task | One agent builds the feature, a second one reads it once |
| **When the person reviews** | Before every merge | Whenever they like, also after the merge |
| **Size of a pull request** | Small enough to read | The same |

### Which one fits?

| Take Human in the Loop | Take Full Agentic Development |
|---|---|
| The feature changes the core of the engine, for example a new `Variant` type. | The feature stands on its own, for example a new node or resource. |
| A mistake is hard to take back: file formats, saved games. | A mistake is easy to take back. |
| You want to learn how it is built. | You want to use the result. |
| The look has to be tried out on the way. | The MOCKUP shows every state. |

The choice is made per feature and written into its FEATURE issue. It can change at any time: the tasks and pull requests look the same in both.

---

## At a glance

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 20, "rankSpacing": 24, "padding": 6, "wrappingWidth": 200}}}%%
flowchart LR
    P1["1 · Feature planning<br>person and AI"] --> G["🟪 APPROVE FEATURE<br>the only gate"] --> P2["2 · Autonomous delivery<br>AI alone"] --> R["Report<br>to the person"]
    R -.->|"a complaint"| P2
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class P1 plan
    class P2 build
    class G person
    class R top
```

- **Phase 1 answers all questions.** What do we want, how does it look, what is it called, what data does it have?
- **Phase 2 only translates.** The AI builds what the plan says and invents nothing.

---

## Phase 1: feature planning

> **Runs:** once per feature · **Leads:** person and AI together · **Ends with:** APPROVE FEATURE

**What do we want, and why?** This phase is exactly the same as in [Human in the Loop](Agentic-AI-Workflow#phase-1-feature-planning). It matters even more here, because it is the only time the person decides before the code exists.

| Issue | Question |
|---|---|
| FEATURE 📦 | What do we want? |
| BRAINSTORM 🧠 | What comes to mind? |
| RESEARCH ✒️ | What does already exist? |
| REQUIREMENTS ✅ | What does it need to pass? |
| CONCEPT 💡 | What does it consist of? |
| MOCKUP 📐 | How does the design look? |
| DATAMODEL 🔢 | What data does it need? |
| CONTRACT 🤝 | What class declarations are needed? |
| DOCS 📚 | How do you use it? |
| PATHS 📂 | Where do the files go? |
| 🟪 APPROVE FEATURE 📝 | Does the human approve it? |

With the yes, the plan is frozen. The AI cannot give this yes itself.

---

## Phase 2: autonomous delivery

> **Runs:** once per feature · **Leads:** AI alone · **Ends with:** the report to the person

**Build it, prove it, hand it over.** Nobody is asked, as long as the plan has the answer.

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 1<br>The feature is approved"] --> A["PLAN TASKS<br>Create the issues in working order"]
    A --> B["BUILD TASK<br>Code, unit tests, class reference"]
    B --> C["CHECK TASK<br>Compile, pre-commit hooks, compare with the plan"]
    C -.->|"not right yet"| B
    C -->|"right"| M["MERGE TASK<br>One pull request into the feature branch"]
    M -->|"next task"| B
    M -->|"no task left"| L["SECOND LOOK<br>Another agent reads the whole feature"]
    L -.->|"findings"| X["FIX 🔨<br>A new task"]
    L -->|"nothing found"| W["COMMON BUILD<br>One build for several features"]
    W --> P["TEST AND PLAYTEST 🎮<br>All tests, examples, screenshots, measurements"]
    P -.->|"findings"| X
    X -.-> W
    P -->|"all green"| F["FINISH 🏁<br>Clean up, check the docs, merge, close"]
    F --> R["Report to the person"]
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class A plan
    class B,M,X,F build
    class C,L,W,P check
    class IN,R top
```

| Step | Runs | What comes out |
|---|---|---|
| PLAN TASKS | once per feature | One issue per task, in working order. People can follow the work there. |
| BUILD TASK | per task | The code with its unit tests and its class reference. |
| CHECK TASK | per task | The changed files compile, the pre-commit hooks pass, the diff matches the plan. |
| MERGE TASK | per task | One pull request, squashed into the feature branch. |
| SECOND LOOK | once per feature | A list of mistakes from an agent that did not write the code. |
| FIX 🔨 | per round of findings | A BUGFIX task with a test that shows the mistake. |
| COMMON BUILD | once for several features | One full build with the C# packages. |
| TEST AND PLAYTEST 🎮 | once for several features | All unit tests, the examples in GDScript and C#, screenshots for the wiki, measurements. |
| FINISH 🏁 | once per feature | Checked docs, a line for the release notes, the feature in the main branch. |

### One agent, one feature

The agent that plans the tasks also builds them. It knows the plan, the code around it and its own earlier tasks, so nothing gets lost in a handover.

- **Its memory is full:** a fresh agent goes on at the next open task. The issues and pull requests tell it everything.
- **Several features at the same time:** each has its own agent and its own branch.

### Why a second look?

Whoever writes the code overlooks their own mistakes, and an AI is no exception. So one other agent reads the whole feature once, before the common build.

For `TimeSpan` ([#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966)) this look found three mistakes that had to be fixed before the release, although every task had been checked. They were fixed in [#2398](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2398).

### One build for several features

A full build with all tests and playtests takes long and needs the whole computer. So it runs once for about five features, never per task.

- **What belongs together is built together.** The features come from one group of the [planned version](Planned-Version-0.4.0#features), for example `TimeSpan`, then `DateTime`, then `Stopwatch`.
- **Red means:** the mistake becomes a BUGFIX task of its feature. The other features go on.
- **A feature reaches the main branch only when everything about it is green.** Tests are never loosened for that.

### How big should a pull request be?

Just as small as with a person in the loop. An AI could read 3000 lines at once, but you could not, and you should be able to check everything later.

| Size | Changed lines of code | Code files | What it means |
|---|---|---|---|
| 🟪 **XS** | up to 150 | up to 4 | Very relaxed. |
| 🟦 **S** | up to 250 | up to 8 | Relaxed. |
| 🟩 **M** | up to 500 | up to 12 | **Just right.** |
| 🟨 **L** | up to 800 | up to 18 | Still fine. |
| 🟧 **XL** | up to 1200 | up to 24 | Only with one sentence why it cannot be split. |
| 🟥 **XXL** | more | more | Too big: split it. |

- **Planned:** at most 600 lines. The aim is 🟩 **M**.
- **While building:** at 800 lines or 18 code files the AI stops and splits the task itself.
- What counts as code: [How big should a pull request be?](Agentic-AI-Workflow#how-big-should-a-pull-request-be)

The branches work the same way too: [How the branches work](Agentic-AI-Workflow#how-the-branches-work).

---

## What the AI may decide

| Situation | What the AI does |
|---|---|
| The plan has the answer | Builds it exactly like that. |
| A small gap that nobody notices from the outside, such as an internal name | Decides, and writes it down. |
| A gap that changes the public API, the look or the behavior for the user | Asks the person, and goes on with another task meanwhile. |
| Two parts of the plan contradict each other | Asks the person. |
| The same thing fails twice | Asks a second strong AI. Still red: it stops this feature and reports. |

It never does these things alone:

- approve a feature
- publish a release
- change the frozen plan
- loosen or remove a test
- delete a branch, or anything else for good

Every decision lands on the [Action-Decision-Dashboard](Agentic-AI-Workflow#the-action-decision-dashboard) and in its issue. With only one gate, this page is the most important one for the person: it shows what was decided without them.

---

## Reviewing afterwards

The work is done, but it is not carved in stone. The person can look at everything whenever they like.

| You want to know | Look at |
|---|---|
| What is finished? | The report |
| What did the AI decide alone? | The dashboard |
| How was one part built? | The pull request of the task |
| Does it look like the MOCKUP? | The screenshots in the PLAYTEST issue |
| Is it fast enough? | The table "expected against measured" |

**Something is wrong?** Write it as a comment, on the pull request or on the issue.

| What it is | What happens |
|---|---|
| A bug, or not as planned | The feature is opened again and gets a BUGFIX task. |
| A wish, the plan stays the same | A new task of the feature. |
| The plan was wrong | Phase 1 first: the text is changed, you approve it, then it is built. |
| You do not want the feature any more | One command takes back the whole feature: `git revert -m 1 <merge commit>`. |

---

## The price

- **You see mistakes later.** What is missing in the plan shows up only in the finished feature. An hour more in phase 1 pays off.
- **You know the code less well.** Read at least the pull requests of the parts you want to change yourself one day.
- **It uses a lot of computing at once.** The number of agents is limited, so the computer and the usage limits hold out.

---

**See also:** [Human in the Loop](Agentic-AI-Workflow) for the workflow with four gates · [Develop a feature from A to Z](How-To-Develop-A-Feature) for the technical steps · [Issue Symbols](Issue-Symbols) for all title prefixes
