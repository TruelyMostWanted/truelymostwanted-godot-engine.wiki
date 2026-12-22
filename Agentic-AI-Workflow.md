# Agentic AI Workflow: Human in the Loop

**Abstract.** The AI does most of the work, you make the decisions. Every feature is planned on paper, built in small tasks and checked against the plan. The work has four phases, and each one ends with your yes. What you get is a feature you can still explain.

> [!NOTE]
> Features that are already being built finish with their old issues.

<!-- toc: manual -->
<!-- toc -->
**Contents**

1\. [Introduction](#1-introduction)<br>
&emsp;1.1\. [Motivation](#11-motivation)<br>
&emsp;1.2\. [The problem](#12-the-problem)<br>
&emsp;1.3\. [The idea](#13-the-idea)<br>
2\. [Basics](#2-basics)<br>
&emsp;2.1\. [Words you need](#21-words-you-need)<br>
&emsp;2.2\. [GitHub rules](#22-github-rules)<br>
&emsp;2.3\. [Optimal pull request size for humans](#23-optimal-pull-request-size-for-humans)<br>
3\. [Methodology](#3-methodology)<br>
&emsp;3.1\. [Overview](#31-overview)<br>
&emsp;&emsp;3.1.1\. [The five gates](#311-the-five-gates)<br>
&emsp;&emsp;3.1.2\. [Roles](#312-roles)<br>
&emsp;3.2\. [Phase 1: feature planning](#32-phase-1-feature-planning)<br>
&emsp;&emsp;3.2.1\. [How to read a plan](#321-how-to-read-a-plan)<br>
&emsp;&emsp;3.2.2\. [How big should a feature be?](#322-how-big-should-a-feature-be)<br>
&emsp;3.3\. [Phase 2: task planning](#33-phase-2-task-planning)<br>
&emsp;&emsp;3.3.1\. [In which order?](#331-in-which-order)<br>
&emsp;&emsp;3.3.2\. [What is in a task?](#332-what-is-in-a-task)<br>
&emsp;3.4\. [Phase 3: building](#34-phase-3-building)<br>
&emsp;&emsp;3.4.1\. [Only translate, never invent](#341-only-translate-never-invent)<br>
&emsp;&emsp;3.4.2\. [Where does feedback go?](#342-where-does-feedback-go)<br>
&emsp;3.5\. [Phase 4: completion](#35-phase-4-completion)<br>
&emsp;&emsp;3.5.1\. [Why two gates at the end?](#351-why-two-gates-at-the-end)<br>
4\. [When no person is there](#4-when-no-person-is-there)<br>
5\. [The Action-Decision-Dashboard](#5-the-action-decision-dashboard)<br>
6\. [How the texts are written](#6-how-the-texts-are-written)
<!-- /toc -->


## 1. Introduction

### 1.1. Motivation

Working with AI agents feels great at first. You describe what you want, and a little later there is code.

But is it still your project if you no longer know how it works? We want the speed of the agents, and still know what was built and why.

---

### 1.2. The problem

An agent that gets "build feature X" decides hundreds of things alone: names, data, looks, edge cases. You see them for the first time in a 3000-line pull request.

Nobody reviews that well. The work did not disappear, it moved from writing to reviewing.

---

### 1.3. The idea

The agents work, you decide.

- **Decide early**, in short issues you can read in two minutes.
- **Build** only what was decided.
- **Review** small results against those decisions.

Many small looks at the right moment, instead of one huge look too late.

---

## 2. Basics

### 2.1. Words you need

| Word | Meaning |
|---|---|
| **Feature** | Something a user can do afterwards, for example pick a date. |
| **Task** | One small part of a feature: one issue, one pull request (GitLab: merge request). |
| **Pull request** | The changes of one task, line by line. |
| **Agent** | An AI with one job. It knows only what it reads. |
| **Phase** | One part of the way, with one job. |
| **Gate** | The work waits for your yes. Shown in 🟪. |

---

### 2.2. GitHub rules

An **issue** says what is wanted, a **branch** holds the work, a **pull request** shows what changed.

```mermaid
%%{init: {"gitGraph": {"mainBranchName": "main", "rotateCommitLabel": false}}}%%
gitGraph
    commit id: "last feature"
    branch "920-feature"
    commit id: "plan approved"
    branch "2101-code"
    commit id: "class"
    commit id: "tests"
    checkout "920-feature"
    merge "2101-code" id: "task 1 (squash)" type: HIGHLIGHT
    branch "2102-ui"
    commit id: "control"
    checkout "920-feature"
    merge "2102-ui" id: "task 2 (squash)" type: HIGHLIGHT
    checkout "main"
    merge "920-feature" id: "merge commit"
```

*`main` stands for our main branch `truely-godot-engine`. The task numbers are examples.*

**Issues**

- No work without an issue.
- The FEATURE is the parent. Its steps and tasks are sub-issues, in working order.
- Decisions go into the issue text. Comments are for talking.
- A label shows the size of a task, from `merge-request: xs` to `merge-request: xxl`. The issue keeps the estimate, the pull request gets the real size.

**Branches**

- Name: `<issue number>-<kind>-<short name>`, for example `920-feature-date-time`.
- Every feature has a branch. Every task has its own, which starts from it.
- Only finished features reach the main branch.
- No branch is ever deleted.

**Pull requests**

- One task, one pull request, one topic. It links its issue.
- A task is **squashed** into the feature branch: one task, one commit.
- A finished feature gets a **merge commit**. So one command can take it back: `git revert -m 1 <merge commit>`.
- GitHub closes issues by itself only for the main branch. The AI closes the task issues.

<details>
<summary><b>Tracker, epic, feature, task: how the issues are nested</b></summary>

| Level | What it is | Done when |
|---|---|---|
| **Tracker** | One version with its goal, date and features. | All its features are closed. |
| **Epic**, only when needed | One big thing, split into at least two features. | All its features are closed. |
| **Feature** | One goal, useful on its own. | All its issues are closed. |
| **Task** | One small part, one pull request. | The pull request is merged. |

On GitLab, sub-issues are called child items.

</details>

<details>
<summary><b>What does the status of an issue say?</b></summary>

| Status | Meaning |
|---|---|
| `Backlog` | On hold. |
| `Todo` | Open, nobody works on it. |
| `In progress` | It is planned, built, tested or repaired. |
| `In review` | A gate waits for you. |
| `Done` | Closed. A feature only after its last gate. |

</details>

---

### 2.3. Optimal pull request size for humans

Small enough that you really read it. One task is one pull request, so this is also the size of a task.

| Size | Changed lines of code | Code files | What it means |
|---|---|---|---|
| 🟪 **XS** | up to 150 | up to 4 | Very relaxed. |
| 🟦 **S** | up to 250 | up to 8 | Relaxed. |
| 🟩 **M** | up to 500 | up to 12 | **Just right.** |
| 🟨 **L** | up to 800 | up to 18 | Still fine. |
| 🟧 **XL** | up to 1200 | up to 24 | Only with one sentence why it cannot be split. |
| 🟥 **XXL** | more | more | Too big: split it. |

- **Planned:** at most 600 lines. Aim for 🟩 **M**, code always grows a little.
- **While building:** at 800 lines or 18 code files the AI stops, and the task is split.
- **Lines and files give two sizes.** The bigger one counts.
- **One topic stays together.** Never cut in the middle of a thought to reach a number.

> [!IMPORTANT]
> **Only code files count**, because only code has to be read line by line.

| Counts | Does not count |
|---|---|
| `.h`, `.cpp`, `.cs`, `.gd`, `.gdshader` | Resources and scenes: `.tres`, `.tscn` |
| Build and CI scripts: `SCsub`, `.py`, `.yml` | Images, music, sounds, 3D models, videos |
| Code inside a scene or resource | Unit tests, docs, generated files |

So a pull request with 30 images or 10 3D characters is still 🟪 **XS**. You look at them and say yes or no.

<details>
<summary><b>More about the numbers</b></summary>

- **Changed lines** are the added and the deleted ones together.
- The `.h` and the `.cpp` of one class count as **one** file.
- Many files with only a few lines each: at most 🟧 **XL**, as long as the lines stay within 🟨 **L**.
- The sizes are based on [Pull Request Size](https://github.com/marketplace/pull-request-size). Our steps are more even, and we also count files.

</details>

---

## 3. Methodology

### 3.1. Overview

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 20, "rankSpacing": 24, "padding": 6, "wrappingWidth": 200}}}%%
flowchart LR
    P1["1 · Feature planning"] --> G1["🟪 APPROVE<br>FEATURE"] --> P2["2 · Task planning"] --> G2["🟪 APPROVE<br>TASKS"] --> P3["3 · Building<br>task by task"] --> G3["🟪 REVIEW<br>TASK"]
    G3 -->|"next task"| P3
    G3 -->|"no task left"| P4["4 · Completion"] --> G4["🟪 REVIEW<br>FEATURE"] --> G5["🟪 APPROVE<br>COMPLETION"]
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    class P1,P2 plan
    class P3 build
    class P4 check
    class G1,G2,G3,G4,G5 person
```

| Phase | In one sentence | Ends with |
|---|---|---|
| **1 · Feature planning** | Decide everything on paper. | 🟪 APPROVE FEATURE |
| **2 · Task planning** | Cut the plan into small, ordered tasks. | 🟪 APPROVE TASKS |
| **3 · Building** | Build and check one task after another. | 🟪 REVIEW TASK, for each task |
| **4 · Completion** | Test the whole feature, then finish it. | 🟪 REVIEW FEATURE, then 🟪 APPROVE COMPLETION |

#### 3.1.1. The five gates

| Gate | Your question | After your yes |
|---|---|---|
| 🟪 **APPROVE FEATURE** | Is this what I want? | The plan is frozen. |
| 🟪 **APPROVE TASKS** | Are these the right steps? | Building starts. |
| 🟪 **REVIEW TASK** | Is this part right? | The task is merged into the feature branch. |
| 🟪 **REVIEW FEATURE** | Does the whole feature work and feel right? | The last cleanup starts. |
| 🟪 **APPROVE COMPLETION** | Is everything finished? | The feature goes into the main branch. |

- **Setting the issue to Done is enough.** No comment, no message.
- **Something should change?** Write it down. The gate stays open until it is fixed.

#### 3.1.2. Roles

The team is the same as in [Full Agentic](Full-Agentic-Development#311-roles). Only the gates are different.

| Department | Agents |
|---|---|
| **Planning** | Feature director, feature planner, UI/UX designer, task planner |
| **Development** | Development director, developer |
| **Art** | Art director, 2D artist, 3D artist, audio artist |
| **Quality Assurance (QA)** | QA director, unit tester, reviewer, playtester, finalizer |
| **Service** | Mimic, reporter, analyzer |

The **orchestrator** stands above them, starts the directors and merges. Nobody checks their own work.

---

### 3.2. Phase 1: feature planning

> **Runs:** once per feature · **Leads:** you and the AI together · **Ends with:** 🟪 APPROVE FEATURE

**What do we want, and why?** Everything is decided on paper. No code yet.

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
    PA --> RP["🟪 APPROVE FEATURE 📝<br>Does the human approve it?"]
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
| BRAINSTORM 🧠 | What comes to mind? | Ideas: must, nice, out. |
| RESEARCH ✒️ | What does already exist? | Classes and libraries that already help. |
| REQUIREMENTS ✅ | What does it need to pass? | Numbered sentences, each with its proof. |
| CONCEPT 💡 | What does it consist of? | How it works, step by step. |
| MOCKUP 📐 | How does the design look? | A picture of every screen in every state. |
| DATAMODEL 🔢 | What data does it need? | Every variable with its C++ type, size and an example. |
| CONTRACT 🤝 | What class declarations are needed? | One wiki page per class with every public name. |
| DOCS 📚 | How do you use it? | The guide in the wiki, written before the code. |
| PATHS 📂 | Where do the files go? | Every file the feature adds, edits or removes. |
| 🟪 APPROVE FEATURE 📝 | Does the human approve it? | Yes, or a list of changes. |

- **The AI asks, you answer.** One question at a time, in plain words, with a recommendation.
- **Answers are kept.** They go into the issue they belong to and into the table of questions and decisions in the FEATURE.
- **It exists already?** Then the feature is closed with a link. Parts of it go into the concept.

#### 3.2.1. How to read a plan

APPROVE FEATURE links everything. Three looks are enough, in this order:

| Look at | Ask yourself |
|---|---|
| **1. MOCKUP** | Can I picture it? |
| **2. DOCS** and CONTRACT | Do I want to use it like this? |
| **3. REQUIREMENTS** | Is something missing or wrong? |

#### 3.2.2. How big should a feature be?

**One thing that people can use on its own.**

| Sign | Example | Result |
|---|---|---|
| It needs an "and" to explain it | "Plays videos one after another **and** blends between them" | Two features |
| People would use one part alone | Audio commands without an audio playlist | Two features |
| One thing, but more than about 6 tasks | A very large editor | One epic, split into features |

**Do not split** when a part is of no use alone. A data type and its own control stay one feature.

<details>
<summary><b>What is an epic?</b></summary>

- It holds only features, at least two. Never tasks or pull requests.
- It plans roughly: the goal, a BRAINSTORM 🧠 and the features in order. Each feature is then planned on its own.
- Every feature is useful alone. The first one is the smallest useful version.
- The playtest of the last feature checks how all of them work together.
- There is no epic inside an epic.

The AI proposes a split as soon as it notices one. You decide. The earlier, the cheaper.

</details>

<details>
<summary><b>Requirements: an example</b></summary>

| REQ | What must be true | Proof |
|---|---|---|
| REQ-1 | Cancelling a save leaves the old file unchanged | unit test |
| REQ-2 | Loading a large file shows its progress | playtest |

They say **what** the feature must do. The concept says **how**. Tasks and tests use the same numbers.

</details>

<details>
<summary><b>Mockup, data model, contract: where to start?</b></summary>

| You already have an idea of | Order |
|---|---|
| the classes | CONTRACT → DATAMODEL → MOCKUP |
| the design | MOCKUP → CONTRACT → DATAMODEL |
| the data | DATAMODEL → CONTRACT → MOCKUP |

A later part may change an earlier one, so all three are finished together. A feature without a user interface still gets a mockup: it shows where a user meets it.

</details>

---

### 3.3. Phase 2: task planning

> **Runs:** once per feature · **Leads:** AI · **Ends with:** 🟪 APPROVE TASKS

**In which small steps do we build it?**

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 1<br>The feature is approved"] --> A["PLAN TASKS"]
    A --> KU["UI/UX 🎨<br>PackedScenes, Controls, layout,<br>styling, theme, localized texts, ..."] & KC["CODE 💻<br>Unit tests, data types, API,<br>inspector, docks, ..."] & KA["ART 🧱<br>Images, 3D models, audio,<br>video, VFX, ..."] & KF["FILES 📁<br>Scenes, resources, ..."]
    KU & KC & KA & KF --> B["ORDER TASKS"]
    B --> R["🟪 APPROVE TASKS"]
    R -->|"Done"| GO["Phase 3<br>Building"]
    R -.->|"change it"| A
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class A,KU,KC,KA,KF,B plan
    class R person
    class IN,GO top
```

| Step | What comes out |
|---|---|
| PLAN TASKS | The feature cut into tasks. Each has one topic, one kind and one pull request. |
| ORDER TASKS | The tasks in working order. They are merged in the same order. |
| 🟪 APPROVE TASKS | Yes to the list, or changes. |

**Keep together what belongs together.** Split only when a task gets bigger than 🟨 L, is useful alone, or blocks many others.

#### 3.3.1. In which order?

From the inside to the outside. Every task needs only the ones before it.

| Order | Kind | What | Example title |
|---|---|---|---|
| 1 | CODE 💻 | Data types and resource classes | `CODE 💻 Add the video commands` |
| 2 | CODE 💻 | Servers and logic | `CODE 💻 Extend the scene notifications with priorities` |
| 3 | CODE 💻 | Node classes | `CODE 💻 Add the 3D collision chunks` |
| 4 | ART 🧱 | Icons, 2D, 3D, audio, video | `ART 🧱 Add the piano roll icons` |
| 5 | UI/UX 🎨 | Control classes | `UI/UX 🎨 Add the time span picker` |
| 6 | UI/UX 🎨 | Inspectors, docks and windows | `UI/UX 🎨 Redesign the piano roll dock` |
| 7 | FILES 📁 | Test project, scenes, resources, examples | `FILES 📁 Add the time span picker examples` |

- **The number of tasks is free.** A row can have several or none.
- **The title** is kind, verb, topic. The verb is Add, Extend, Adjust, Refactor or Redesign.
- **Unit tests** belong to their CODE task.

#### 3.3.2. What is in a task?

First the goal in one or two lines, the size, and what must be built before. Then the steps:

| Step | CODE 💻 | UI/UX 🎨 | ART 🧱 | FILES 📁 |
|---|---|---|---|---|
| **1** | Read and understand | Read and understand | Read and understand | Read and understand |
| **2** | Create the class | Build the scene | Look at the model | Create the folders |
| **3** | Implement | Look | Make | Resources |
| **4** | Write the unit tests | Behavior | Import | Scenes |
| **5** | Document it | Try it | Look at it in the editor | Scripts |
| **6** | Try it in the test project | Check and hand over | Check and hand over | Play through |
| **7** | Check and hand over | | | Check and hand over |

- A step that is not needed falls away.
- Each step names its requirements and files.
- The last step holds REVIEW TASK and the merge.

---

### 3.4. Phase 3: building

> **Runs:** per task · **Leads:** AI, then you · **Ends with:** 🟪 REVIEW TASK

**Build it, check it, show it.** One task after another, exactly as planned.

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 2<br>The tasks are approved"] --> B["BUILD TASK"]
    NEW["From phase 4<br>A new task"] --> B
    B --> C["CHECK TASK<br>Compile, test, compare with the plan"]
    C -.->|"findings"| X["FIX 🔨<br>Same pull request"]
    X --> C
    C -->|"nothing found"| R["🟪 REVIEW TASK<br>Does the human want changes?"]
    R -.->|"change it"| X
    R -.->|"the plan must change"| P1["Phase 1<br>Change the text first"]
    R -->|"Done"| M["MERGE TASK<br>Into the feature branch"]
    M -->|"next task"| B
    M -->|"no task left"| GO["Phase 4<br>Completion"]
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class B,X,M build
    class C check
    class R person
    class IN,NEW,P1,GO top
```

| Step | What comes out |
|---|---|
| BUILD TASK | The task, exactly as planned, with its unit tests. |
| CHECK TASK | The changes compile, the tests are green, and it matches the plan. Screens are compared by screenshot. |
| FIX 🔨 | All findings fixed, in the same pull request. |
| 🟪 REVIEW TASK | Yes, or a list of changes. |
| MERGE TASK | One commit in the feature branch. |

- **You see a task only when the AI finds nothing more.**
- **Building goes on while you look.** The next task may already start, merging keeps the order.
- **The same thing fails twice?** The AI stops and asks.
- **No full build here.** It comes once, in phase 4.

#### 3.4.1. Only translate, never invent

| Kind | Follows |
|---|---|
| CODE 💻 | DOCS, CONTRACT and REQUIREMENTS |
| UI/UX 🎨 | MOCKUP, without any difference |
| ART 🧱 | MOCKUP and DOCS |
| FILES 📁 | DOCS and DATAMODEL |

- **Something is missing or cannot work?** Stop, change the plan first, then go on.
- **Tests take their values from the plan**, never from the code.
- **Art from outside** gets its source and license noted.

#### 3.4.2. Where does feedback go?

| What it is | Where it goes |
|---|---|
| A bug, or not as planned | FIX, same pull request |
| A wish, the plan stays the same | FIX, same pull request |
| The plan must change | Phase 1 first, then building goes on |
| A new idea, or something found in phase 4 | A new task at the end of the list |

---

### 3.5. Phase 4: completion

> **Runs:** once per feature · **Leads:** AI, then you · **Ends with:** 🟪 REVIEW FEATURE and 🟪 APPROVE COMPLETION

**Does it all work together, and is it really finished?**

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 3<br>No task left"] --> T["TEST RUN<br>Full build, all unit tests"]
    T --> L["SECOND LOOK<br>Another agent reads the whole feature"]
    L -->|"findings or red tests"| X["FIX 🔨"]
    L -->|"nothing found"| P["PLAYTEST 🎮<br>Examples, screenshots, measurements"]
    X --> P
    P -.->|"findings"| X
    P -->|"all green"| R["🟪 REVIEW FEATURE<br>Does it feel right?"]
    R -.->|"change it"| N["Phase 3<br>A new task"]
    R -->|"Done"| C["CLEANUP<br>Docs, release line, leftovers"]
    C --> A["🟪 APPROVE COMPLETION<br>Is everything finished?"]
    A -.->|"something is left"| C
    A -->|"Done"| E["CLOSE 🏁<br>Into the main branch"]
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class X,C,E build
    class T,L,P check
    class R,A person
    class IN,N top
```

| Step | What comes out |
|---|---|
| TEST RUN | One full build and all unit tests. |
| SECOND LOOK | A list of mistakes and slow places in the whole feature. |
| FIX 🔨 | A BUGFIX with a test for each mistake. |
| PLAYTEST 🎮 | Examples in GDScript and C#, screenshots, expected against measured. |
| 🟪 REVIEW FEATURE | Yes, or a list of changes. |
| CLEANUP | No leftovers, checked docs with real screenshots, one line for the release notes. |
| 🟪 APPROVE COMPLETION | Yes, or what is still missing. |
| CLOSE 🏁 | The feature is in the main branch, all its issues are closed. |

- **One build for several features.** About five finished ones can share it.
- **One review sees the whole feature.** It finds what no single task shows, for example a memory leak.
- **Fast enough?** The requirements have the number. Without one, the AI measures and you decide.
- **Making it faster** never changes the public names. All tests run again.
- **Tests are never loosened.**

#### 3.5.1. Why two gates at the end?

- **REVIEW FEATURE is about the result.** You try it out. Changes are still normal here.
- **APPROVE COMPLETION is about the rest.** Docs, release line and open issues are done, and nothing reaches the main branch without you.

---

## 4. When no person is there

The work does not have to stop:

| | You are away | Fully automatic |
|---|---|---|
| Questions | the AI answers | the AI answers |
| REVIEW TASK | decided by the AI reviewers | decided by the AI reviewers |
| All other gates | wait for you | accepted by the AI, with a note |

- The AI takes the recommended option and marks the answer as its own. You can reopen it later.
- It never publishes a release, deletes something for good, changes the frozen plan or loosens a test.

You want the AI to work alone from the start? Then take [Full Agentic](Full-Agentic-Development).

---

## 5. The Action-Decision-Dashboard

Every decision on one page: when, who, the question, the answer, the issue and the pull request.

- The newest come first. What was decided without you stands out in color.
- The issue is the record, the dashboard is the overview.
- It is a private page for you, not part of this wiki.

---

## 6. How the texts are written

- Short and direct, with one thread from top to bottom.
- Built with the template of their type.
- Titled `TYPE symbol Title`, for example `CONTRACT 🤝 Name the API of DataTableReader`.
- Something is open? It is asked, not hidden.

Whoever knows Godot should understand any issue without opening the code.

---

**See also:** [Agentic Workflows](Agentic-Workflows) · [Develop a feature from A to Z](How-To-Develop-A-Feature) · [Issue Symbols](Issue-Symbols)
