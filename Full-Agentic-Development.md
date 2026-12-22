# Agentic AI Workflow: Full Agentic Development

> [!NOTE]
> **Draft.** This workflow is a proposal and not in use yet.

**Abstract.** Strong AI models can plan, build and check a whole feature alone. This page describes a workflow that lets them. The person still decides **what** is built: the AI plans every feature on paper, with pictures and docs, and nothing is built before the person approves it. From then on the AI works alone. It cuts the feature into tasks, builds them, tests them and merges them. Everything it does stays in small issues and pull requests, so the person can look it up, review it and complain at any time.

<!-- toc -->
**Contents**

1\. [At a glance](#at-a-glance)<br>
2\. [Phase 1: feature planning](#phase-1-feature-planning)<br>
&emsp;2.1\. [Why numbered requirements?](#why-numbered-requirements)<br>
3\. [Phase 2: autonomous delivery](#phase-2-autonomous-delivery)<br>
&emsp;3.1\. [One agent, one feature](#one-agent-one-feature)<br>
&emsp;3.2\. [Why a second look?](#why-a-second-look)<br>
&emsp;3.3\. [One build for several features](#one-build-for-several-features)<br>
&emsp;3.4\. [How big should a pull request be?](#how-big-should-a-pull-request-be)<br>
4\. [What the AI may decide](#what-the-ai-may-decide)<br>
5\. [Reviewing afterwards](#reviewing-afterwards)
<!-- /toc -->

## At a glance

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 20, "rankSpacing": 24, "padding": 6, "wrappingWidth": 200}}}%%
flowchart LR
    P1["1 · Feature planning<br>AI plans, pictures and docs"] --> G["🟪 APPROVE FEATURE<br>the only gate"] --> P2["2 · Autonomous delivery<br>AI alone"] --> R["Report<br>to the person"]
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

> **Runs:** once per feature · **Leads:** AI, the person decides · **Ends with:** APPROVE FEATURE

**What do we want, and how will it look and feel?** The AI does the thinking and writes it down. The person looks at the two things they will use later: the pictures and the docs.

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    F["FEATURE 📦<br>What do we want?"] --> R["RESEARCH ✒️<br>What does already exist?"]
    R -->|"all of it"| X["Feature closed,<br>with a link to what exists"]
    R -->|"nothing, or only parts"| C["CONCEPT 💡<br>How does it work, and what must it pass?"]
    C --> M["MOCKUP 📐<br>How does it look?"]
    M --> D["DOCS 📚<br>How do you use it?"]
    D --> G["APPROVE FEATURE 📝<br>Does the human approve it?"]
    G -->|"Done"| GO["Phase 2<br>Autonomous delivery"]
    G -.->|"change it"| C
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef look fill:#0a3069,stroke:#54aeff,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class R,C plan
    class M,D look
    class G person
    class F,X,GO top
```

| Issue | Question | What comes out | The person |
|---|---|---|---|
| FEATURE 📦 | What do we want? | One goal in plain words, what belongs to it and what does not. | gives the goal |
| RESEARCH ✒️ | What does already exist? | Classes and APIs that already help. | can skip it |
| CONCEPT 💡 | How does it work, and what must it pass? | The way it works, the numbered requirements, the data it stores. | can skip it |
| MOCKUP 📐 | How does it look? | A finished picture of every screen in every state. | **looks at it** |
| DOCS 📚 | How do you use it? | The class pages with every public name, and the guide, both in the wiki. | **reads it** |
| 🟪 APPROVE FEATURE 📝 | Does the human approve it? | Yes, or a list of changes. | **decides** |

- **No screen, no MOCKUP.** A feature without a user interface goes straight from the CONCEPT to the DOCS.
- **The docs are the contract.** They are written before the code. What stands on a class page is built exactly like that.
- **A question only the person can answer** is asked at once, with a recommendation. Everything else the AI decides and writes down.

With the yes, the plan is frozen. The AI cannot give this yes itself.

### Why numbered requirements?

The CONCEPT holds a short list: `REQ-1`, `REQ-2` and so on. Each one is a sentence that can be proven, for example "`from_hours(4)` shows 4 hours in the inspector".

- The tests take their expected values from this list and from the docs, never from the code. Otherwise a test only proves that the code does what the code does.
- The tasks, the second look and the playtest name the same numbers, so nothing is forgotten.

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

Small enough that a person can read it later. An AI could read 3000 lines at once, but you could not.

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

Every feature has its own branch, and every task a branch from it: [How the branches work](Agentic-AI-Workflow#how-the-branches-work).

---

## What the AI may decide

| Situation | What the AI does |
|---|---|
| The plan has the answer | Builds it exactly like that. |
| Which files and tasks are needed | Decides it in PLAN TASKS. |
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

**See also:** [Agentic Workflows](Agentic-Workflows) for the choice between the workflows · [Develop a feature from A to Z](How-To-Develop-A-Feature) for the technical steps · [Issue Symbols](Issue-Symbols) for all title prefixes
