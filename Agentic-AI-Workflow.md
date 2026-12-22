# Agentic AI Workflow: Human in the Loop

**Abstract.** AI agents can write a whole feature while you get a coffee. The hard part comes after: you have to review, understand and maintain code you never really had a part in. This page describes a workflow in which agents do most of the work, but a person makes the decisions that shape the project. Every feature is planned on paper first, built in small tasks and then checked against that plan. What you get is a feature you can still explain, and a written record of why it looks the way it does.

---

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
&emsp;1.1\. [Motivation](#motivation)<br>
&emsp;1.2\. [The problem](#the-problem)<br>
&emsp;1.3\. [The idea](#the-idea)<br>
2\. [At a glance](#at-a-glance)<br>
3\. [The words we use](#the-words-we-use)<br>
&emsp;3.1\. [What does the status of an issue say?](#what-does-the-status-of-an-issue-say)<br>
4\. [The six phases](#the-six-phases)<br>
5\. [Phase 1: feature planning](#phase-1-feature-planning)<br>
&emsp;5.1\. [How big should a feature be?](#how-big-should-a-feature-be)<br>
6\. [Phase 2: task planning](#phase-2-task-planning)<br>
&emsp;6.1\. [In which order?](#in-which-order)<br>
&emsp;6.2\. [What is in a task?](#what-is-in-a-task)<br>
&emsp;6.3\. [Only translate, never invent](#only-translate-never-invent)<br>
&emsp;6.4\. [How big should a pull request be?](#how-big-should-a-pull-request-be)<br>
&emsp;6.5\. [How the branches work](#how-the-branches-work)<br>
7\. [Phase 3: task implementation](#phase-3-task-implementation)<br>
8\. [Phase 4: task validation](#phase-4-task-validation)<br>
9\. [Phase 5: feature validation](#phase-5-feature-validation)<br>
10\. [Phase 6: feature completion](#phase-6-feature-completion)<br>
11\. [Who leads](#who-leads)<br>
12\. [When no person is there](#when-no-person-is-there)<br>
13\. [The Action-Decision-Dashboard](#the-action-decision-dashboard)<br>
14\. [How the texts are written](#how-the-texts-are-written)
<!-- /toc -->

## Introduction

### Motivation

Working with AI agents feels great at first. You describe what you want, and a little later there is code. It makes you feel highly productive.

But can you still call it your project if you no longer know how it works? How it is structured, which conventions it follows, and what exactly was done? We want to use the speed of the agents and still be able to answer these questions.

### The problem

With full agentic coding, you take yourself out of the development loop. An agent that gets "build feature X" decides hundreds of things alone: names, data, UI, edge cases. You see them for the first time in a 3000-line pull request, full of classes and logic you were never involved in.

Nobody reviews that well. The work did not disappear, it moved: from writing code to reviewing it. And there it becomes the bottleneck.

### The idea

Agents do most of the work, you keep the decisions. Think of Scrum as a base: a project goes through planning, implementation and evaluation. A big goal is an epic, an epic is split into features, and a feature into small tasks that are done one after another.

- **Decide early**, in short issues you can read in two minutes.
- **Build** only what was decided.
- **Review** the result against those decisions.

Ten small looks at the right moment instead of one huge look too late. Along the way, every decision and everything we learn is written down in this repository, so you can look up later why something was built the way it is.

---

## At a glance

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 20, "rankSpacing": 24, "padding": 6, "wrappingWidth": 200}}}%%
flowchart LR
    P1["1 · Feature planning<br>🟪 APPROVE FEATURE"] --> P2["2 · Task planning<br>🟪 APPROVE TASKS"] --> P3["3 · Task<br>implementation"]
    P3 --> P5["5 · Feature validation<br>🟪 REVIEW FEATURE"] --> P6["6 · Feature<br>completion"]
    P3 <==> P4["4 · Task validation<br>🟪 REVIEW TASK"]
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    class P1,P2 plan
    class P3,P6 build
    class P4,P5 check
```

🟦 planning · 🟩 building · 🟧 checking · 🟪 **gate: the person decides**

| Phase | In one sentence |
|---|---|
| [1 · Feature planning](#phase-1-feature-planning) | Decide everything on paper. |
| [2 · Task planning](#phase-2-task-planning) | Cut the plan into small, ordered tasks. |
| [3 · Task implementation](#phase-3-task-implementation) | Do the next task exactly as planned. |
| [4 · Task validation](#phase-4-task-validation) | Check it, send findings back, merge it. |
| [5 · Feature validation](#phase-5-feature-validation) | Build once, then try the whole feature. |
| [6 · Feature completion](#phase-6-feature-completion) | Clean up, check the docs, close. |

The thick arrow: phases 3 and 4 play **ping-pong**: one does the work, the other checks it, until nothing is found.

---

## The words we use

| Word | What it means |
|---|---|
| **Workflow** | The whole way of one feature, from the idea to the closed feature. |
| **Phase** | One part of the workflow with one job: plan, build, check or finish. |
| **Step** | One box of a phase. |
| **Task** | One small part of the feature: one issue and one pull request (GitLab: merge request). |
| **Round** | One ping-pong of a task: do it, check it, send findings back. |
| **Gate** | A point that opens only with a yes. There are four, shown in 🟪. |

<details>
<summary><b>Who takes part</b></summary>

| Who | What they do |
|---|---|
| **Person** | Decides at the gates. "Human in the loop" is the normal case. |
| **Orchestrator** | The AI that starts the agents, publishes their texts, builds and merges. It writes no feature itself. |
| **Role agent** | An AI with one job and fixed rules. There is one for every step, for example researcher or code reviewer. |
| **Phase agent** | An AI that does all steps of one phase in one go. Phases 3 and 4 never share one: who builds a task does not check it. |
| **Advisor** | A strong AI that gives a second opinion on hard decisions and knows which model fits which work. It changes nothing itself. |
| **Human agent** | An AI that answers for the person while they are away. |

</details>

<details>
<summary><b>Tracker, feature, task: how the issues are nested</b></summary>

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    T["TRACKER ⏱️<br>one version: goal, date"] --> F1["FEATURE 📦 1"] & E["EPIC 🧩<br>one big thing"]
    E --> F2["FEATURE 📦 2"] & F3["FEATURE 📦 3"]
    F1 --> P["Planning issues<br>phases 1 and 2"] & K1["TASK 1<br>phases 3 and 4"] & K2["TASK 2<br>phases 3 and 4"] & V["Closing issues<br>phases 5 and 6"]
    K1 --> R1["Pull request 1"]
    K2 --> R2["Pull request 2"]
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class T,E,F1,F2,F3 top
    class P plan
    class K1,K2,R1,R2 build
    class V check
```

| Level | What it is | Done when |
|---|---|---|
| **Tracker** | One version with its goal, its date and its features. | All its features are closed. |
| **Epic** (only when needed) | One big thing, always split into at least two features. | All its features are closed. |
| **Feature** | One goal in plain words, useful on its own. | All its issues are closed. |
| **Task** | One small part of the feature, one pull request. | The pull request is merged. |

The issues of a feature stand in working order. Read them from top to bottom and you know its whole story.

</details>

---

### What does the status of an issue say?

GitHub shows a status next to the title of every issue. It means the same for every kind of issue:

| Status | Meaning |
|---|---|
| `Backlog` | On hold. |
| `Todo` | Still open, nobody works on it. |
| `In progress` | It is planned, built, tested or repaired. A feature with all tasks closed stays here until its test is done. |
| `In review` | Any APPROVE or REVIEW waits for the person. |
| `Done` | Closed. A feature only when all its tasks, the playtest, the reviews and the approvals are done. |

A pull request has boxes only for what is proven when it is merged. What the whole feature must still show is a box in its PLAYTEST issue.

## The six phases

Every phase below looks the same: a short card, the diagram, a table of its steps, then the details to fold out.

- A solid arrow is the normal way, a dotted arrow is the way back.
- Dark grey boxes show where you come from and where you go next.

> 🔵 **Frozen:** steps, order and names of the six diagrams change only when the person says so.

---

## Phase 1: feature planning

> **Runs:** once per feature · **Leads:** person and AI together · **Ends with:** APPROVE FEATURE

**What do we want, and why?** Everything is decided here, on paper. No code yet.

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    F["FEATURE 📦<br>What do we want?"] --> B["BRAINSTORM 🧠<br>What comes to mind?"]
    B --> R["RESEARCH ✒️<br>What does already exist?"]
    R -->|"all of it"| X["Feature closed,<br>with a link to what exists"]
    R -->|"nothing, or only parts"| RQ["REQUIREMENTS ✅<br>What does it need to pass?"]
    RQ --> C["CONCEPT 💡<br>What does it consist of?"]
    C --> M["MOCKUP 📐<br>How does the design look?"]
    C --> D["DATAMODEL 🔢<br>What data does it need?"]
    C --> K["CONTRACT 🤝<br>What class declarations are needed?"]
    M & D & K --> DC["DOCS 📚<br>How do you use it?"]
    DC --> PA["PATHS 📂<br>Where do the files go?"]
    PA --> RP["APPROVE FEATURE 📝<br>Does the human approve it?"]
    RP -->|"Done"| GO["Phase 2<br>Task planning"]
    RP -.->|"change it"| RQ
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef part fill:#0a3069,stroke:#54aeff,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class B,R,RQ,C,DC,PA plan
    class RP person
    class M,D,K part
    class F,X,GO top
```

| Issue | Question | What comes out |
|---|---|---|
| FEATURE 📦 | What do we want? | One goal in plain words. |
| BRAINSTORM 🧠 | What comes to mind? | Ideas, sorted into must, nice and out. Sometimes also: "these are two features". |
| RESEARCH ✒️ | What does already exist? | Classes and APIs that already help. |
| REQUIREMENTS ✅ | What does it need to pass? | Numbered sentences in user words, each with its proof. No solution yet. |
| CONCEPT 💡 | What does it consist of? | How it works, step by step. |
| MOCKUP 📐 | How does the design look? | A finished picture of every screen in every state. |
| DATAMODEL 🔢 | What data does it need? | Every variable with its C++ type and size, and an example. |
| CONTRACT 🤝 | What class declarations are needed? | One wiki page per class with every public name. |
| DOCS 📚 | How do you use it? | The guide in the wiki, written before the code. |
| PATHS 📂 | Where do the files go? | Every file the feature adds, edits or removes, folder by folder. |
| APPROVE FEATURE 📝 | Does the human approve it? | Yes or no to the whole plan. |

### How big should a feature be?

**One feature is one thing that people can use on its own.** Small features make small pull requests, so the splitting starts here and not in the code.

| Sign | Example | Result |
|---|---|---|
| It needs an "and" to explain it | "Plays videos one after another **and** blends between them" | Two features: playlist and transition |
| People would use one part without the other | Audio commands without an audio playlist | Two features |
| It is one thing, but needs more than about 6 tasks | A very large editor | One epic, split into features |

**Do not split** when a part is of no use alone. A data type and its own control or inspector stay one feature.

<details>
<summary><b>What is an epic?</b></summary>

**An epic holds only features, never tasks or pull requests.**

- It has **at least two features**. Only one left? Then it is a feature, not an epic.
- It plans only roughly: the goal, a BRAINSTORM 🧠 and the list of features in order. Everything else is planned in each feature, with its own six phases.
- **Every feature is useful alone.** The first one is the smallest useful version, the next ones build on it.
- The playtest of the last feature also checks how all of them work together.
- There is no epic inside an epic.

Nobody has to know it from the start: a feature becomes an epic when its brainstorm shows one big thing with several parts. Epics that were already planned before this rule stay as they are.

</details>

<details>
<summary><b>When do we notice it?</b></summary>

No step gets a new question for this. "These are two things" is a **result** that can come out of a step:

| Step | Its question stays | Possible result | Splitting now costs |
|---|---|---|---|
| BRAINSTORM 🧠 | What comes to mind? | The ideas belong to two things. | almost nothing |
| CONCEPT 💡 | What does it consist of? | Two parts work without each other. | little |
| ORDER TASKS | Which task needs which? | The list is too long, or falls into two groups. | more: finished texts have to move |

- The AI says what it noticed and proposes the split. **The person decides.**
- Each new feature gets its own phase 1. The features link each other, so nothing is lost.
- The 6 tasks are a first estimate. We adjust the number when we have measured our own features.

</details>

<details>
<summary><b>What APPROVE FEATURE means</b></summary>

- The issue holds only links: to the issues of this phase and to the wiki pages. So everybody looks at the work itself.
- **Marking it as Done is enough.** No comment and no message is needed, phase 2 starts.
- Something should change: the issue it belongs to is changed, APPROVE FEATURE stays open.

</details>

<details>
<summary><b>Research: what if it exists already?</b></summary>

- All of it exists: the issue links it, the feature is closed.
- Parts exist: they go into the concept, so nothing is built twice.

</details>

<details>
<summary><b>Requirements: an example</b></summary>

| REQ | What must be true | Proof |
|---|---|---|
| REQ-1 | Cancelling a save leaves the old file unchanged | unit test |
| REQ-2 | Loading a large file shows its progress | playtest |

- Requirements come before the concept, because the concept is the answer to them.
- Each task names the numbers it fulfils. Phases 4 and 5 tick them off.
- **What** the feature must do is decided here, **how** it is solved in the concept.

</details>

<details>
<summary><b>Mockup, data model, contract: where to start?</b></summary>

Start with the part you already have an idea for:

| You already have | Order |
|---|---|
| a rough idea of the classes | CONTRACT → DATAMODEL → MOCKUP |
| an idea of the design | MOCKUP → CONTRACT → DATAMODEL |
| an idea of the data | DATAMODEL → CONTRACT → MOCKUP |

A later part may change an earlier one, so all three are finished together. A feature without UI still gets a mockup: it shows where a user meets it.

</details>

<details>
<summary><b>How the AI asks, and where the answers live</b></summary>

- The AI interviews the person: one question at a time, in plain words, with options and a recommendation.
- In the contract, every single name is confirmed.
- The wiki holds the class pages and the guide, first 🟡 Planned, then 🔵 Frozen.
- Everything else is the text of its own issue. The text is what holds now, comments only show how it came to that.
- These texts are reviewed by an AI reviewer and by the person.

</details>

---

## Phase 2: task planning

> **Runs:** once per feature · **Leads:** AI · **Ends with:** APPROVE TASKS

**In which small steps do we build it?** Here we plan the issues and the pull requests of the feature:

| In this workflow | On GitHub | On GitLab |
|---|---|---|
| Feature | issue with sub-issues | issue with child items |
| **Task** | **one issue (`CODE 💻`, `UI/UX 🎨`, `ART 🧱` or `FILES 📁`) + one pull request (PR)** | **one issue + one merge request (MR)** |
| Order of the tasks | order of the sub-issues | order of the child items |

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 1<br>The feature is approved"] --> A["PLAN TASKS"]
    NEW["From phase 5<br>Something is missing"] --> A
    A --> KU["UI/UX 🎨<br>PackedScenes, Controls, layout,<br>styling, theme, localized texts, ..."] & KC["CODE 💻<br>Unit tests, data types, API,<br>inspector, docks, ..."] & KA["ART 🧱<br>Images, 3D models, audio,<br>video, VFX, ..."] & KF["FILES 📁<br>Scenes, resources, ..."]
    KU & KC & KA & KF --> B["ORDER TASKS"]
    B --> R["APPROVE TASKS"]
    R -->|"Done"| GO["Phase 3<br>Task implementation"]
    R -.->|"change it"| A
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class A,KU,KC,KA,KF,B plan
    class R person
    class IN,NEW,GO top
```

| Step | Question | What comes out |
|---|---|---|
| PLAN TASKS | In which small steps? | The feature cut into tasks. |
| UI/UX 🎨 | Which screens and controls? | Tasks from the mockup. |
| CODE 💻 | Which classes? | Tasks from the contract and the data model. |
| ART 🧱 | Which images, models and sounds? | Tasks from the mockup and the docs. |
| FILES 📁 | Which scenes and resources? | Tasks from the docs and the data model. |
| ORDER TASKS | Which task needs which? | The task issues in working order. The PRs are merged in the same order. |
| APPROVE TASKS | Does the human approve the steps? | Yes or no to the list. |

**Every task has one domain, one kind and one pull request.** A domain is one part of the feature, for example its schema, its editor or its windows. The same domain never gets two tasks of the same kind.

Keep together what belongs together. Split only for a reason:

- **Too big:** together it would be more than 🟨 L. Then the domain is cut into smaller parts.
- **Useful alone:** other features need this part too.
- **Others wait for it:** the part blocks more tasks and should be done early.

Example: a new data type, its inspector and a small control, 200 lines together. That is **one** CODE task. Its reviewer sees the type and how it is used at the same time.

### In which order?

From the inside to the outside. Every task needs only the ones before it, so one AI can build them from top to bottom.

| Order | Kind | What | Example title |
|---|---|---|---|
| 1 | CODE 💻 | Data types and resource classes | `CODE 💻 Add the video commands` |
| 2 | CODE 💻 | Servers and logic | `CODE 💻 Extend the scene notifications with priorities` |
| 3 | CODE 💻 | Node classes | `CODE 💻 Add the 3D collision chunks` |
| 4 | ART 🧱 | Icons, then 2D, 3D, audio, video, one task per kind | `ART 🧱 Add the piano roll icons` |
| 5 | UI/UX 🎨 | Control classes | `UI/UX 🎨 Add the time span picker` |
| 6 | UI/UX 🎨 | Inspectors, docks and windows | `UI/UX 🎨 Redesign the piano roll dock` |
| 7 | FILES 📁 | The test project, then scenes and resources, the example of the guide last | `FILES 📁 Add the time span picker examples` |

- **The number of tasks is free.** A step can have several tasks or none.
- **The title is kind + verb + domain.** The verb is Add, Extend, Adjust, Refactor or Redesign. The classes stand in the task text, the requirements say how it is checked.
- **Unit tests** are part of each CODE task, after its functions. A big set of tests can be its own CODE task.
- A file that another task needs moves up in the order.

### What is in a task?

The goal in one or two lines with the size and what must be built before. Then steps with checkboxes, in the order a person would work in. Every step uses what the one before made.

| Step | CODE 💻 | UI/UX 🎨 | ART 🧱 | FILES 📁 |
|---|---|---|---|---|
| **1** | Read and understand | Read and understand | Read and understand | Read and understand |
| **2** | Create the class | Build the scene | Look at the model | Create the folders |
| **3** | Implement | Look | Make | Resources |
| **4** | Write the unit tests | Behavior | Import | Scenes |
| **5** | Document it | Try it | Look at it in the editor | Scripts |
| **6** | Try it in the test project repository | Check and hand over | Check and hand over | Play through |
| **7** | Check and hand over | | | Check and hand over |

- **A step that is not needed falls away.** Only the first and the last one are always there.
- **Create the class** means: header, empty functions, registered, and it compiles.
- **The unit tests** follow the functions. Their expected values come from the CONTRACT, never from the code.
- **Every box** names its requirements, for example `REQ-1`, and its files.
- **The last step** holds the two boxes of the person, REVIEW TASK and REVIEW MERGE-REQUEST, and the MERGE.

### Only translate, never invent

Phase 3 reads and builds. It does not think up anything.

| Kind | Stays as close as possible to |
|---|---|
| CODE 💻 | DOCS, CONTRACT and REQUIREMENTS |
| UI/UX 🎨 | MOCKUP, without any difference |
| ART 🧱 | MOCKUP and DOCS |
| FILES 📁 | DOCS and DATAMODEL |

- Every task links the REQUIREMENTS issue with its numbers, and the CONTRACT.
- The contract names every class and function with its signature, also the internal ones.
- A name or a behaviour is missing: stop, complete phase 1, then go on.

### How big should a pull request be?

Small enough that a person can really read it. One task is one pull request, so this is also the size of a task.

| Size | Changed lines of code | Code files | What it means |
|---|---|---|---|
| 🟪 **XS** | up to 150 | up to 4 | Very relaxed. |
| 🟦 **S** | up to 250 | up to 8 | Relaxed. |
| 🟩 **M** | up to 500 | up to 12 | **Just right.** |
| 🟨 **L** | up to 800 | up to 18 | Still fine. |
| 🟧 **XL** | up to 1200 | up to 24 | Only with one sentence why it cannot be split. |
| 🟥 **XXL** | more | more | Too big: split it. |

- Lines and files give two sizes: the bigger one counts.
- The `.h` and the `.cpp` of one class count as **one** file.
- Many files with only a few lines each: at most 🟧 **XL**, as long as the lines stay within 🟨 **L**.

Two limits keep a task readable:

- **Planned:** at most 600 lines. The aim is 🟩 **M**, 🟧 **XL** is never planned. Code always grows a little while it is built.
- **While building:** at 800 lines or 18 code files the AI stops and reports, and the task is split.

The size is also a label, from `merge-request: xs` to `merge-request: xxl`. An open task has the estimate. After the merge it gets the real size.

*The sizes are derived from [Pull Request Size](https://github.com/marketplace/pull-request-size) and adapted for this project.*

> [!IMPORTANT]
> **Only code files count**, because only code has to be read line by line.

| Counts | Does not count |
|---|---|
| `.h`, `.cpp`, `.cs`, `.gd`, `.gdshader` | Resources and scenes: `.tres`, `.tscn` |
| Build and CI scripts: `SCsub`, `.py`, `.yml` | Images, music, sounds, 3D models, videos |
| Code inside a scene or resource | Unit tests, docs, generated files |

So a pull request with 50 resource files, 30 images, 20 songs or 10 3D characters is still 🟪 **XS**. Nobody reads them line by line: you open them, look or listen, and say yes or no.

<details>
<summary><b>Why these numbers</b></summary>

- **Changed lines** are the added and the deleted ones together.
- **Review quality:** in a very big pull request the attention drops, and the review becomes a rubber stamp.
- **Merge speed:** a small one is read today, a big one waits.
- **The limits are for people.** An AI reads 800 lines as easily as 100.
- **Context still wins:** one topic stays together. Never cut in the middle of a thought only to reach a number, and never add a second topic because there is room.
- **Adapted:** in the original, `L` goes from 100 to 499 lines. Our steps are more even, and we also count files.

</details>

<details>
<summary><b>What comes first, and what if the list changes?</b></summary>

- The order stands in [In which order?](#in-which-order)
- A task turns out too big while building: the AI splits it and says so.
- A task is added or dropped: the AI asks first.

</details>

### How the branches work

A feature has its own branch, and every task has a branch that starts from it.

```mermaid
%%{init: {"gitGraph": {"mainBranchName": "main", "rotateCommitLabel": false}}}%%
gitGraph TB:
    commit id: "last feature"
    branch "1616-feature"
    commit id: "Phase 2: tasks approved"
    branch "1627-code"
    commit id: "Phase 3: tests"
    commit id: "Phase 3: class"
    commit id: "Phase 4: fix"
    checkout "1616-feature"
    merge "1627-code" id: "Phase 4: task 1 (squash)" type: HIGHLIGHT
    branch "1630-ui"
    commit id: "Phase 3: control"
    commit id: "Phase 4: feedback"
    checkout "1616-feature"
    merge "1630-ui" id: "Phase 4: task 2 (squash)" type: HIGHLIGHT
    checkout "main"
    commit id: "another feature"
    checkout "1616-feature"
    merge "main" id: "Before phase 5: get the news"
    commit id: "Phase 6: cleanup, docs"
    checkout "main"
    merge "1616-feature" id: "Phase 6: merge commit"
```

`main` stands for our main branch `truely-godot-engine`. The squares are the tasks. Each one holds all commits of its task branch as **one** commit.

What happens in the issues at the same time:

| Workflow | Git |
|---|---|
| Phase 2: the tasks are approved | The feature branch starts from `truely-godot-engine`. |
| Phase 3: SELECT NEXT TASK | The task branch starts from the feature branch. |
| Phase 3: PERFORM TASK, FIX | As many commits as you like on the task branch. |
| Phase 4: MERGE | **Squash** into the feature branch: one task = one commit. |
| Before phase 5 | `truely-godot-engine` is merged into the feature branch once, so it is up to date. |
| Phase 5: a new task | Again a task branch from the feature branch. |
| Phase 6: CLOSE | **Merge commit** into `truely-godot-engine`. The task commits stay. |

The rules:

1. **Names:** `<issue number>-<kind>-<short name>`, for example `1616-feature-create-table-window` and `1627-code-table-spec`.
2. **A task goes only into its feature branch**, never directly into `truely-godot-engine`.
3. **N tasks = N commits**, plus a few for cleanup and docs. That is why the last merge is never a squash.
4. **`truely-godot-engine` gets only finished features**, after the yes in REVIEW FEATURE.
5. **No branch is deleted.**
6. **Closing:** GitHub closes issues by itself only when a pull request goes into the main branch. The AI closes the task issues.

<details>
<summary><b>Why not a squash for the whole feature?</b></summary>

- One commit for everything hides which task brought a bug.
- With the merge commit both views work: `git log --first-parent` shows one line per feature, `git log` shows every task.
- The whole feature can still be taken back with one command: `git revert -m 1 <merge commit>`.

</details>

---

## Phase 3: task implementation

> **Runs:** per task · **Leads:** AI · **Ends with:** a ping to phase 4

**Do it.** This phase gives orders, not questions. Everything is already decided.

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 2<br>The tasks are approved"] --> S["SELECT NEXT TASK"]
    MG["From phase 4<br>The last task is merged"] --> S
    S -->|"next task"| W["PERFORM TASK"]
    S -->|"no task left"| P5["Phase 5<br>Feature validation"]
    PO["From phase 4<br>Pong: findings"] --> X["FIX 🔨"]
    W & X -->|"ping"| P4["Phase 4<br>Task validation"]
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class S,W,X build
    class IN,MG,P5,PO,P4 top
```

| Step | Order |
|---|---|
| SELECT NEXT TASK | Take the first open one in the order. |
| PERFORM TASK | Build it exactly as the plan says. |
| FIX 🔨 | Fix all findings of the round, in the same pull request. |

What PERFORM TASK means for each kind:

- **UI/UX:** build what the MOCKUP and DOCS show.
- **CODE:** create the class, build what the CONTRACT and DOCS say, then write the unit tests.
- **ART:** make what the MOCKUP and DOCS show, for example a 3D model in Blender. Note its license.
- **FILES:** make the scenes and resources that the DOCS and DATAMODEL describe.

> **Something is unclear or cannot work?** Stop, change the text in phase 1 first, then go on.

---

## Phase 4: task validation

> **Runs:** per task · **Leads:** AI, then the person · **Ends with:** REVIEW TASK and the merge

**Is this task right?**

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 3<br>Ping: please check"] --> B["COMPILE"]
    B --> T["RUN TESTS"]
    T --> C["COMPARE WITH PLAN"]
    C -->|"nothing found"| F["REVIEW TASK"]
    C -.->|"findings of all steps"| X["Pong: phase 3<br>FIX, same task"]
    F -.->|"change it"| X
    F -.->|"the plan must change"| P1["Phase 1<br>Change the text first"]
    F -->|"nothing"| M["MERGE"]
    M --> GO["Phase 3<br>SELECT NEXT TASK"]
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class B,T,C,M check
    class F person
    class IN,X,P1,GO top
```

| Step | Question | What comes out |
|---|---|---|
| COMPILE | Does the changed code compile? | Only the changes are compiled. Art is imported. |
| RUN TESTS | Are the tests of this task green? | Green tests, no errors in the console. |
| COMPARE WITH PLAN | Does it match contract and mockup? | A list of differences. Screens are compared by screenshot. |
| REVIEW TASK | What does the human want to change? | Yes, or a list of changes. |
| MERGE | Did the human say yes? | The pull request is one commit in the [feature branch](#how-the-branches-work). |

- The person sees a task only when the AI finds nothing more.
- The same thing fails twice: the AI stops and asks.

<details>
<summary><b>Where does feedback go?</b></summary>

| What it is | Goes to |
|---|---|
| A bug, or not as planned | Phase 3, same pull request |
| A wish, the plan stays the same | Phase 3, same pull request |
| The plan must change | Phase 1 first, then phase 3 |
| A new idea | Phase 2: a new task at the end of the list |
| Something found in phase 5 | Phase 2: a new task |

</details>

<details>
<summary><b>More about the checks</b></summary>

- The only question is **"does it match phase 1?"** A difference is a finding, even if the code is good.
- There is no full build and no code review here. Both come once per feature, in phase 5.
- While the person looks at a task, the next one may already be built. Merging keeps the order.

</details>

---

## Phase 5: feature validation

> **Runs:** once per feature · **Leads:** AI, then the person · **Ends with:** REVIEW FEATURE

**Does it all work together?**

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 3<br>No task left"] --> B["BUILD PROJECT"]
    B --> TP["TEST PROJECT"]
    TP --> P["PLAYTEST 🎮"]
    P -->|"nothing found"| ME["MEASURE ⚡"]
    P -.->|"findings"| N["Phase 2<br>A new task"]
    ME --> RC["REVIEW CODE 📝"]
    RC -->|"too slow, or mistakes"| O["OPTIMIZE ⚡"]
    O -->|"measure again"| ME
    RC -->|"nothing found"| R["REVIEW FEATURE"]
    R -.->|"change it"| N
    R -->|"Done"| GO["Phase 6<br>Feature completion"]
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class B,TP,P,ME,RC,O check
    class R person
    class IN,N,GO top
```

| Step | Question | What comes out |
|---|---|---|
| BUILD PROJECT | Does the whole feature build? | One full build with the C# packages. |
| TEST PROJECT | Can it be used as the docs say? | Working examples in GDScript and C#. |
| PLAYTEST 🎮 | Do all tasks work together? | A report with screenshots. |
| MEASURE ⚡ | Is it fast and small enough? | A table: expected against measured. |
| REVIEW CODE 📝 | Is the code correct, and where is time lost? | A list of mistakes and slow places. |
| OPTIMIZE ⚡ | How do we fix it? | A better version, then a new measurement. |
| REVIEW FEATURE | Does the human approve it? | Yes, or a list of changes. |

<details>
<summary><b>One build is enough</b></summary>

- The full build runs once, after the last task.
- The person can also say "one build for X issues". Then several finished features share it.

</details>

<details>
<summary><b>Why the code is reviewed here, and always once</b></summary>

- Tests and the comparison with the plan do not see everything: a memory leak or a rare crash stands in no plan.
- The review knows the measurements, so it looks at the slow places first.
- One review sees the whole feature and how its parts work together, instead of six small ones.
- Something needs a new decision: it becomes a new task or a change in phase 1.

</details>

<details>
<summary><b>When is it fast enough?</b></summary>

- The goal is the number in the requirements. Reached: go on.
- No number there: only measure and show it. The person decides.
- OPTIMIZE changes only the inside, never the contract. All tests run again.
- The same goal is missed twice: the AI stops and asks.

</details>

---

## Phase 6: feature completion

> **Runs:** once per feature · **Leads:** AI · **Ends with:** the closed feature

**Is anything left over?**

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 5<br>The result is approved"] --> A["CLEANUP"]
    A --> B["CHECK DOCS 📚"]
    B --> C["CHANGELOG"]
    C --> D["CLOSE 🏁"]
    D --> GO["Next feature<br>of the tracker"]
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class A,B,C,D build
    class IN,GO top
```

| Step | Question | What comes out |
|---|---|---|
| CLEANUP | Is anything left over? | No leftover files, glossary up to date. |
| CHECK DOCS 📚 | Do the docs match the result? | Checked pages with real screenshots and numbers. |
| CHANGELOG | What is new for the user? | One line for the release notes. |
| CLOSE 🏁 | Is every issue closed? | The feature branch is merged into the [main branch](#how-the-branches-work), the feature is closed. |

---

## Who leads

- **The AI leads:** it delivers a result, the person confirms or corrects it.
- **The person leads:** the AI asks good questions until the answer is on the table, then writes it down.

<details>
<summary><b>One feature as a conversation</b></summary>

```mermaid
sequenceDiagram
    participant P as Person
    participant O as Orchestrator (AI)
    participant A as Role agents (AI)
    O->>P: brainstorm, one question at a time
    P-->>O: idea, must, nice, out
    O->>A: research: does it exist?
    A-->>O: facts, useful classes
    loop rest of phase 1, issue by issue
        O->>P: one question, options, recommendation
        P-->>O: decision
        O->>A: write the draft, review the text
        O->>O: set the issue to Done
    end
    O->>P: APPROVE FEATURE, links to all issues and wiki pages
    P-->>O: Done, the feature is approved
    O->>P: APPROVE TASKS, the list of tasks in order
    P-->>O: Done, the tasks are approved
    loop phases 3 and 4, task by task
        O->>A: build the task
        A-->>O: ping: please check
        O->>A: compile, test, review, compare with the plan
        A-->>O: pong: findings, until nothing is found
        O->>P: REVIEW TASK, please try it
        P-->>O: yes, or a list of changes
        O->>O: merge
    end
    O->>A: build once, check the whole feature
    O->>P: REVIEW FEATURE
    P-->>O: Done
    O->>A: clean up, check the docs, close
```

</details>

---

## When no person is there

The work does not have to stop. A **human agent** answers the questions for the person.

| | The person is away | Fully automatic |
|---|---|---|
| Questions | human agent | human agent |
| APPROVE FEATURE, APPROVE TASKS, REVIEW FEATURE | wait for the person | accepted by the AI, with a note |
| REVIEW TASK | decided by the AI reviewers | decided by the AI reviewers |

It never publishes a release, never deletes something for good, never changes a frozen decision and never loosens a test. The person can reopen every answer later.

<details>
<summary><b>How the human agent decides</b></summary>

- It takes the recommended option, unless a rule or an earlier decision says otherwise.
- It thinks like a careless user: nothing may behave unpredictably.
- It asks back when a question is unclear, instead of guessing.
- Hard design questions go to the **advisor** first.
- Nothing is skipped because nobody watches.
- An API and its UI stay one feature, like `TimeSpan` and `TimeSpanPicker` ([#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966)). A neighbour idea becomes its own feature, like `Stopwatch` ([#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942)).
- Each answer is written into its issue, marked "Decided by the human agent".

</details>

---

## The Action-Decision-Dashboard

Every decision lands on one page: when, who, the question, the answer, the issue and the pull request.

- The newest decisions come first. What was decided without the person stands out in color.
- The issue is the record, the dashboard is the overview.
- It is a private page for the person, not part of this wiki.

---

## How the texts are written

- Short and direct: bullets, small paragraphs, one thread from top to bottom.
- Built with the template of its type.
- Titled `TYPE symbol Title`, for example `CONTRACT 🤝 Name the API of DataTableReader`. All types: [Issue Symbols](Issue-Symbols).
- Something is open: it is asked, not hidden.

Whoever knows Godot should understand any issue without opening the code.

---

**See also:** [Full Agentic Development](Full-Agentic-Development), the sister workflow with one gate · [Develop a feature from A to Z](How-To-Develop-A-Feature) for the technical steps · [Issue Symbols](Issue-Symbols) for all title prefixes
