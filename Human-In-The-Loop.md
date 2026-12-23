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
2\. [Foundations](#2-foundations)<br>
3\. [Methodology](#3-methodology)<br>
&emsp;3.1\. [Overview](#31-overview)<br>
&emsp;&emsp;3.1.1\. [The five gates](#311-the-five-gates)<br>
&emsp;&emsp;3.1.2\. [Roles](#312-roles)<br>
&emsp;3.2\. [Phase 1: feature planning](#32-phase-1-feature-planning)<br>
&emsp;3.3\. [Phase 2: task planning](#33-phase-2-task-planning)<br>
&emsp;&emsp;3.3.1\. [In which order?](#331-in-which-order)<br>
&emsp;&emsp;3.3.2\. [What is in a task?](#332-what-is-in-a-task)<br>
&emsp;3.4\. [Phase 3: building](#34-phase-3-building)<br>
&emsp;&emsp;3.4.1\. [Only translate, never invent](#341-only-translate-never-invent)<br>
&emsp;&emsp;3.4.2\. [Where does feedback go?](#342-where-does-feedback-go)<br>
&emsp;3.5\. [Phase 4: completion](#35-phase-4-completion)<br>
&emsp;&emsp;3.5.1\. [Why two gates at the end?](#351-why-two-gates-at-the-end)<br>
4\. [When no person is there](#4-when-no-person-is-there)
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

## 2. Foundations

What both workflows share has its own pages. Look something up when you need it:

[Terms](Workflow-Terms) · [GitHub Rules](Workflow-GitHub-Rules) · [Pull Request Size](Workflow-Pull-Request-Size) · [Feature Size](Workflow-Feature-Size) · [The Team](Workflow-Team) · [Reading a Plan](Workflow-Reading-a-Plan) · [Questions and Decisions](Workflow-Questions-and-Decisions) · [AI Costs](Workflow-AI-Costs)

**Settings and limits:** [Parameters and Limits](Workflow-Parameters) · [The Load Guard](Workflow-Load-Guard)

---

## 3. Methodology

### 3.1. Overview

```mermaid
%%{init: {"themeVariables": {"fontSize": "16px"}, "flowchart": {"nodeSpacing": 40, "rankSpacing": 30, "padding": 10, "wrappingWidth": 340}}}%%
flowchart TD
    P1["1 · Feature planning"] --> G1["🟪 APPROVE FEATURE"]
    G1 --> P2["2 · Task planning"]
    P2 --> G2["🟪 APPROVE TASKS"]
    G2 --> P3["3 · Building, one task"]
    P3 --> G3["🟪 REVIEW TASK"]
    G3 -->|"next task"| P3
    G3 -->|"no task left"| P4["4 · Completion"]
    P4 --> G4["🟪 REVIEW FEATURE"]
    G4 --> G5["🟪 APPROVE COMPLETION"]
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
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

It is the same team as in Full Agentic. Four directors lead planning, development, art and quality, and nobody checks their own work.

All agents and their jobs: [The Team](Workflow-Team)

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
    DC --> RP["🟪 APPROVE FEATURE 📝<br>Does the human approve it?"]
    RP -->|"Done"| GO["Phase 2<br>Task planning"]
    RP -.->|"change it"| RQ
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef part fill:#0a3069,stroke:#54aeff,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class B,R,RQ,C,DC plan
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
| CONCEPT 💡 | What does it consist of? | How it works, step by step. New folders and classes. |
| MOCKUP 📐 | How does the design look? | A picture of every screen in every state. |
| DATAMODEL 🔢 | What data does it need? | Every variable with its C++ type, size and an example. |
| CONTRACT 🤝 | What class declarations are needed? | One wiki page per class with every public name. |
| DOCS 📚 | How do you use it? | The guide in the wiki, written before the code. |
| 🟪 APPROVE FEATURE 📝 | Does the human approve it? | Yes, or a list of changes. |

- **The AI asks, you answer.** One question at a time, in plain words, with a recommendation.
- **Answers are kept.** They go into the issue they belong to and into the [table of questions and decisions](Workflow-Questions-and-Decisions), a comment of the FEATURE.
- **It exists already?** Then the feature is closed with a link. Parts of it go into the concept.

**Before you say yes:** [Reading a Plan](Workflow-Reading-a-Plan) shows the three things to look at, and how big a feature should be.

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
- Each step names its requirements and files. There is no list of all files to read first: an agent needs only the ones of its task.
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

**See also:** [Agentic Workflows](Agentic-Workflows) · [Develop a feature from A to Z](How-To-Develop-A-Feature) · [Issue Symbols](Issue-Symbols)
