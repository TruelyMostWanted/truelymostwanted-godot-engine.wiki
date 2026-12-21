# Agentic AI Workflow: Human in the Loop

How this project lets AI agents do most of the work while a person stays in control of every decision that matters.

The idea in one sentence: **split each feature into small issues, decide everything on paper first, and review the result against that paper.**

<!-- toc -->
**Contents**

1\. [Why split at all](#why-split-at-all)<br>
2\. [Workflow, phase, step, gate](#workflow-phase-step-gate)<br>
3\. [The three levels](#the-three-levels)<br>
4\. [The six phases](#the-six-phases)<br>
&emsp;4.1\. [Phase 1: feature planning](#phase-1-feature-planning)<br>
&emsp;4.2\. [Phase 2: task planning](#phase-2-task-planning)<br>
&emsp;4.3\. [Phase 3: task implementation](#phase-3-task-implementation)<br>
&emsp;4.4\. [Phase 4: task validation](#phase-4-task-validation)<br>
&emsp;4.5\. [Phase 5: feature validation](#phase-5-feature-validation)<br>
&emsp;4.6\. [Phase 6: feature completion](#phase-6-feature-completion)<br>
&emsp;4.7\. [Where does feedback go?](#where-does-feedback-go)<br>
5\. [Who leads](#who-leads)<br>
6\. [Order makes it reviewable](#order-makes-it-reviewable)<br>
7\. [When no person is there](#when-no-person-is-there)<br>
8\. [The Action-Decision-Dashboard](#the-action-decision-dashboard)<br>
9\. [How the texts are written](#how-the-texts-are-written)<br>
10\. [In short](#in-short)
<!-- /toc -->

## Why split at all

An agent that gets "build feature X" in one go decides hundreds of things alone: names, data, UI, edge cases. You see them for the first time in a 3000-line pull request. Nobody reviews that well.

So we split:

- **Decisions** are made early, in short issues a person can read in two minutes.
- **Building** follows those decisions and adds none of its own.
- **Reviews** have something to check against: the decisions.

You review ten small things at the right moment instead of one huge thing too late.

## Workflow, phase, step, gate

These words mean the same everywhere in this project:

| Word | What it means | Example |
|---|---|---|
| **Workflow** | The whole way of one feature, from the idea to the closed feature. It runs through six phases. | the workflow of `TimeSpan` |
| **Phase** | One part of the workflow with one job: plan, build, check or finish. Phases 1, 2, 5 and 6 run once per feature, phases 3 and 4 once per round. | phase 3, task implementation |
| **Step** | One box of a phase. It takes the result of the step before and has one role. | DATAMODEL 🔢 |
| **Task** | One small part of the feature that a person can review. One task is one pull request. | the class `TimeSpan`, later its `TimeSpanPicker` |
| **Round** | One ping-pong of a task: phase 3 does the work (ping), phase 4 checks it and sends findings back (pong). A task takes as many rounds as it needs. | round 2: 3 findings, 3 fixed |
| **Gate** | A point that opens only with a yes. There are four. | REVIEW PLAN 📝 after phase 1 |
| **Orchestrator** | The AI that starts the agents, publishes their texts, builds and merges. It writes no feature itself. | selects the next task |
| **Role agent** | An AI with one job and fixed rules. | researcher, code reviewer |
| **Human in the loop** | A person decides at the gates. This is the normal case. | you try the task and say yes |
| **Autonomous mode** | Nobody is there and the person allowed it, for example over night. The AI opens the gates itself and leaves a note. | `Mode=Auto` |

**Workflow of one feature**

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    P1["Phase 1 · Feature planning<br>BRAINSTORM to DOCS"] --> G1{{"Gate<br>REVIEW PLAN 📝"}}
    G1 -->|"yes"| P2["Phase 2 · Task planning<br>PLAN TASKS, ORDER TASKS"]
    G1 -.->|"change it"| P1
    P2 --> G2{{"Gate<br>REVIEW TASKS"}}
    G2 -.->|"change it"| P2
    G2 -->|"yes"| P3["Phase 3 · Task implementation<br>SELECT NEXT TASK, PERFORM TASK"]
    P3 ==>|"ping"| P4["Phase 4 · Task validation<br>COMPILE to COMPARE WITH PLAN"]
    P4 ==>|"pong"| P3
    P4 --> G3{{"Gate<br>FEEDBACK"}}
    G3 -.->|"change it"| P3
    G3 -->|"yes: MERGE, next task"| P3
    P3 -->|"no task left"| P5["Phase 5 · Feature validation<br>BUILD PROJECT to MEASURE"]
    P5 --> G4{{"Gate<br>REVIEW FEATURE"}}
    G4 -.->|"change it: new task"| P2
    G4 -->|"yes"| P6["Phase 6 · Feature completion<br>CLEANUP to CLOSE"]
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    class P1,P2 plan
    class P3,P6 build
    class P4,P5 check
    class G1,G2,G3,G4 person
```

## The three levels

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    T["TRACKER ⏱️<br>one version: goal, date"] --> F1["FEATURE 📦 1"] & F2["FEATURE 📦 2"] & F3["EPIC 🧩 3"]
    F1 --> P["Planning issues<br>phases 1 and 2"] & K1["TASK 1<br>phases 3 and 4"] & K2["TASK 2<br>phases 3 and 4"] & V["Closing issues<br>phases 5 and 6"]
    K1 --> R1["Pull request 1"]
    K2 --> R2["Pull request 2"]
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class T,F1,F2,F3 top
    class P plan
    class K1,K2,R1,R2 build
    class V check
```

The colors stay the same on this page: 🟦 planning, 🟩 building and finishing, 🟧 checking, 🟪 the person decides.

| Level | What it is | Done when |
|---|---|---|
| **Tracker** | One version. Goal, date, the features in order. It mirrors the milestone. | All its features are closed. |
| **Feature / Epic** | One goal in plain words: what a user can do afterwards. It tracks its issues. | All its issues are closed. |
| **Task** | One small part of the feature: one kind (UI/UX, CODING or ART), one pull request. | Its checklist is ticked and its pull request is merged. |

Feature 2 and Epic 3 look exactly like Feature 1 inside. An epic is a feature that is too big for one short text.

## The six phases

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart LR
    P1["1 · Feature<br>planning"] --> P2["2 · Task<br>planning"] --> P3["3 · Task<br>implementation"]
    P3 ==>|"ping"| P4["4 · Task<br>validation"]
    P4 ==>|"pong"| P3
    P3 -->|"no task left"| P5["5 · Feature<br>validation"] --> P6["6 · Feature<br>completion"]
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    class P1,P2 plan
    class P3,P6 build
    class P4,P5 check
```

| Phase | Question | Runs | Ends when |
|---|---|---|---|
| 1 · Feature planning | What do we want? | once per feature | the person approves the plan |
| 2 · Task planning | In which small steps? | once per feature | the person approves the list of tasks |
| 3 · Task implementation | Do it. | per task | the task is done as planned |
| 4 · Task validation | Is this task right? | per task | the person says yes, the pull request is merged |
| 5 · Feature validation | Does it all work together? | once per feature | the person approves the feature |
| 6 · Feature completion | Is anything left over? | once per feature | the feature is closed |

How to read the diagrams:

- 🟦 planning, 🟩 building and finishing, 🟧 checking, 🟪 the person decides, ⬛ where you come from and where you go next.
- A solid arrow is the normal way. A dotted arrow is the way back.

> 🔵 **Frozen.** Steps, order and names of all six diagrams stay as they are. Only the person changes them.

### Phase 1: feature planning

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
    DC --> RP["REVIEW PLAN 📝<br>Does the human approve it?"]
    RP -->|"Done"| GO["Phase 2<br>Task planning"]
    RP -.->|"change it"| C
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef part fill:#0a3069,stroke:#54aeff,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class B,R,RQ,C,DC,RP plan
    class M,D,K part
    class F,X,GO top
```

No code is written here. Each issue answers one question and builds on the result of the one before. The AI sets each one to Done when its text is finished. The last one, REVIEW PLAN, belongs to the person.

| Issue | Question | What comes out | Who leads |
|---|---|---|---|
| FEATURE 📦 | What do we want? | One goal in plain words. | Person |
| BRAINSTORM 🧠 | What comes to mind? | Ideas, sorted into must, nice and out. | Person |
| RESEARCH ✒️ | What does already exist? | Classes and APIs that help, here, in Godot and elsewhere. | AI |
| REQUIREMENTS ✅ | What does it need to pass? | Numbered sentences in user words, each with its proof. No solution yet. | Person |
| CONCEPT 💡 | What does it consist of? | How it works, step by step. Bundles the next three. | Person |
| MOCKUP 📐 | How does the design look? | A finished picture of every screen in every state. A feature without UI shows where a user meets it. | Person |
| DATAMODEL 🔢 | What data does it need? | The variables with their C++ types as JSON or INI, a byte layout from top to bottom, one example record. | Person |
| CONTRACT 🤝 | What class declarations are needed? | One wiki page per class: its job, and every method, signal, property and parameter. | Person |
| DOCS 📚 | How do you use it? | The guide in the wiki, written before the code. | Person |
| REVIEW PLAN 📝 | Does the human approve it? | Yes or no to the whole plan. Marking the issue as Done is enough, then phase 2 starts. | Person |

**After the research there are two ways:**

- The feature exists already: the issue links it and the feature is closed.
- Parts exist: they go into the concept, so nothing is built twice.

**Requirements come before the concept**, because the concept is the answer to them. Example:

| REQ | What must be true | Proof | Decided in |
|---|---|---|---|
| REQ-1 | Cancelling a save leaves the old file unchanged | unit test | link to the answer |
| REQ-2 | Loading a large file shows its progress | playtest | link to the answer |

Each task names the numbers it fulfils. Phases 4 and 5 tick them off one by one. The requirements are also the place where the decisions about **what** the feature does are kept: each row links the question and the answer behind it. Decisions about **how** it is solved are in the concept.

**The concept bundles three parts, and you can start with any of them.** Begin with the one you already have an idea for:

| You already have | Order |
|---|---|
| a rough idea of the classes | CONTRACT → DATAMODEL → MOCKUP |
| an idea of the design | MOCKUP → CONTRACT → DATAMODEL |
| an idea of the data | DATAMODEL → CONTRACT → MOCKUP |

A later part may change an earlier one. So the three are finished together, once they fit. Then all of it goes into the wiki through the docs.

**The plan ends with a review by a person.** REVIEW PLAN is the last issue of the phase:

- It holds only two lists of links: the issues of the phase and the wiki pages. No summary, so every reviewer opens them and looks at the work itself.
- **Marking the issue as Done is enough.** No comment, no tick and no message in the chat is needed. The whole plan is approved then, and the AI goes on with phase 2 without asking again.
- The person wants a change: the issue it belongs to is changed, REVIEW PLAN stays open.
- In a fully automatic run the AI accepts it itself and leaves a note: "Automatically accepted by the AI agent in autonomous mode."

**What lives where:**

- The wiki holds the class pages of the contract and the guide. Until release they carry a status: 🟡 Planned, then 🔵 Frozen. The contract issue only links them.
- Everything else is the text of its own issue. The text is what holds now, the comments show how it came to that.

The AI **interviews** the person: one question at a time, in plain words, with options and a recommendation. In the contract every single name is asked and confirmed.

These texts are reviewed, by an AI reviewer and by the person. Phase 1 and the task list of phase 2 are the only texts reviewed before building.

### Phase 2: task planning

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 1<br>The plan is approved"] --> A["PLAN TASKS"]
    NEW["From phase 5<br>Something is missing"] --> A
    A --> KU["UI/UX 🎨<br>PackedScenes, Controls, layout,<br>styling, theme, localized texts, ..."] & KC["CODING 💻<br>Unit tests, data types, API,<br>inspector, docks, ..."] & KA["ART 🧱<br>Images, 3D models, audio,<br>video, VFX, ..."]
    KU & KC & KA --> B["ORDER TASKS"]
    B --> R["REVIEW TASKS"]
    R -->|"Done"| GO["Phase 3<br>Task implementation"]
    R -.->|"change it"| A
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class A,KU,KC,KA,B plan
    class R person
    class IN,NEW,GO top
```

| Step | Question | What comes out | Who leads |
|---|---|---|---|
| PLAN TASKS | In which small steps do we build it? | The feature cut into tasks. One task is one topic, one kind (UI/UX, CODING or ART) and one pull request, small enough to review. | AI |
| UI/UX 🎨 | Which screens and controls? | Tasks from the MOCKUP: PackedScenes, Controls, layout, styling, theme, localized texts. | AI |
| CODING 💻 | Which classes? | Tasks from the CONTRACT and DATAMODEL: data types, API, inspector, docks, each with its unit tests. | AI |
| ART 🧱 | Which images, models and sounds? | Tasks from the MOCKUP and DOCS: images, 3D models, audio, video, VFX. | AI |
| ORDER TASKS | Which task needs which? | One list of all three kinds in working order: first the classes and the art, then the UI that uses them. | AI |
| REVIEW TASKS | Does the human approve the steps? | Yes or no to the list. | Person |

- The code tasks come from the contract: a class before the classes that use it.
- A good size: one sentence says what the task is about, and about 400 changed lines without tests and docs. Bigger means two tasks.
- A task turns out too big while building: the AI splits it and says so. A task is added or dropped: the AI asks first.
- **Every task has one kind: UI/UX, CODING or ART.** A feature that needs all three gets several tasks.

### Phase 3: task implementation

This phase gives orders, not questions. Everything is decided in phases 1 and 2, here it is only done. Something is unclear or cannot work as planned: stop, change the text in phase 1 first, then go on.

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

| Step | Order | What comes out |
|---|---|---|
| SELECT NEXT TASK | Take the first open one in the order. | The first open task of the list whose needed tasks are merged. Nobody picks freely. |
| PERFORM TASK | **UI/UX:** build it exactly as the MOCKUP and DOCS show.<br>**CODING:** write the unit tests first, from the CONTRACT and REQUIREMENTS, then build it exactly as the CONTRACT and DOCS say.<br>**ART:** make what the MOCKUP and DOCS show, for example a 3D model in Blender over MCP. | The part of the plan that belongs to this task. Art comes with its license. |
| FIX 🔨 | Fix every finding of the round. | All findings fixed together, in the same pull request. |

The kind of the task (UI/UX, CODING or ART) is set in phase 2. The AI leads every step of this phase.

### Phase 4: task validation

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 3<br>Ping: please check"] --> B["COMPILE"]
    B --> T["RUN TESTS"]
    T --> R["REVIEW CODE 📝"]
    R --> C["COMPARE WITH PLAN"]
    C -->|"nothing found"| F["FEEDBACK"]
    C -.->|"findings of all steps"| X["Pong: phase 3<br>FIX, same task"]
    F -.->|"change it"| X
    F -.->|"the plan must change"| P1["Phase 1<br>Change the text first"]
    F -->|"nothing"| M["MERGE"]
    M --> GO["Phase 3<br>SELECT NEXT TASK"]
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class B,T,R,C,M check
    class F person
    class IN,X,P1,GO top
```

| Step | Question | What comes out | Who leads |
|---|---|---|---|
| COMPILE | Does the changed code compile? | Only what changed is compiled, no full build. An ART task is only imported. | AI |
| RUN TESTS | Are the tests of this task green? | The unit tests of this task, no exceptions and no errors in the console. | AI |
| REVIEW CODE 📝 | Is the code correct? | A list of mistakes in the code. | AI |
| COMPARE WITH PLAN | Does it match contract and mockup? | Every difference to requirements, mockup, data model and contract. A UI/UX task is compared by screenshots, screen by screen. | AI |
| FEEDBACK | What does the human want to change? | Yes, or a list of changes. The person sees the task only when the AI found nothing more. | Person |
| MERGE | One task, one pull request | The merged pull request. | AI |

The same thing fails twice: the AI stops and asks.

- The reviews do not ask "do I like this code?". They ask **"does this match phase 1?"**: the names from the contract, the fields from the data model, every requirement number, every screen of the mockup. A difference is a finding, even if the code is good.
- While the person looks at a task, the next one may already be built. Merging keeps the order.
- No full build and no test project here: six tasks would mean six builds. Both come once, in phase 5.

### Phase 5: feature validation

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 3<br>No task left"] --> B["BUILD PROJECT"]
    B --> TP["TEST PROJECT"]
    TP --> P["PLAYTEST 🎮"]
    P -->|"nothing found"| ME["MEASURE ⚡"]
    P -.->|"findings"| N["Phase 2<br>A new task"]
    ME -->|"too slow"| O["OPTIMIZE ⚡"]
    O -->|"measure again"| ME
    ME -->|"goal reached"| R["REVIEW FEATURE"]
    R -.->|"change it"| N
    R -->|"Done"| GO["Phase 6<br>Feature completion"]
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class B,TP,P,ME,O check
    class R person
    class IN,N,GO top
```

| Step | Question | What comes out | Who leads |
|---|---|---|---|
| BUILD PROJECT | Does the whole feature build? | One full build with the C# packages. | AI |
| TEST PROJECT | Can it be used as the DOCS say? | Examples and checks in GDScript and C#, all green. Art is shown in a scene. | AI |
| PLAYTEST 🎮 | Do all tasks work together? | A report on the whole feature, from start to end. | AI |
| MEASURE ⚡ | Is it fast and small enough? | A table: expected against measured. Expected is the number from the REQUIREMENTS. | AI |
| OPTIMIZE ⚡ | Where is it lost, and how do we get it back? | A faster inside in its own pull request, then a new measurement. | AI |
| REVIEW FEATURE | Does the human approve it? | Yes, or a list of changes. The person sees the playtest report with its screenshots and the measurements. | Person |

**One build is enough:** once per feature, after its last task. The person can also say "one build for X issues": then several finished features share one build, and phase 5 starts for all of them together.

**Measuring and optimizing:**

- The goal is reached: go on. Nobody optimizes further without a reason.
- No number in the requirements: only measure and show it. The person decides if it needs to be faster.
- OPTIMIZE changes only the inside, never the contract. After it, the code is compiled and all tests run again.
- The same goal is missed twice: the AI stops and asks.

**There is no extra UI review here.** Phase 4 compares every screen with the mockup, and the person judges how it feels in FEEDBACK and REVIEW FEATURE.

### Phase 6: feature completion

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 5<br>The feature is approved"] --> A["CLEANUP"]
    A --> B["CHECK DOCS 📚"]
    B --> C["CHANGELOG"]
    C --> D["CLOSE 🏁"]
    D --> GO["Next feature<br>of the tracker"]
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class A,B,C,D build
    class IN,GO top
```

| Step | Question | What comes out | Who leads |
|---|---|---|---|
| CLEANUP | Is anything left over? | No leftover files, branches in order, glossary updated. | AI |
| CHECK DOCS 📚 | Do the docs match the result? | Guide and class pages match the result, with screenshots and numbers. | AI |
| CHANGELOG | What is new for the user? | One line for the release notes. | AI |
| CLOSE 🏁 | Is every issue closed? | The closed feature with all its issues. | AI |

### Where does feedback go?

| What it is | Goes to |
|---|---|
| A bug, or not as planned | Phase 3, same pull request |
| A wish, the plan stays the same | Phase 3, same pull request |
| The plan must change | Phase 1: change the text, the person says yes, then phase 3 |
| A new idea | Phase 2: a new task at the end of the list |
| Something found in phase 5 | Phase 2: a new task |

## Who leads

Every issue type has a lead.

- **AI leads:** the AI starts, delivers a result, and the person confirms or corrects it.
- **Person leads:** the person decides. The AI does not present a finished draft. It asks good questions until the answer is on the table, then writes it down.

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
    O->>P: REVIEW PLAN, links to all issues and wiki pages
    P-->>O: Done, the plan is approved
    O->>P: REVIEW TASKS, the list of tasks in order
    P-->>O: Done, the tasks are approved
    loop phases 3 and 4, task by task
        O->>A: build the task
        A-->>O: ping: please check
        O->>A: compile, test, review, compare with the plan
        A-->>O: pong: findings, until nothing is found
        O->>P: FEEDBACK, please try it
        P-->>O: yes, or a list of changes
        O->>O: merge
    end
    O->>A: build once, check the whole feature
    O->>P: REVIEW FEATURE
    P-->>O: Done
    O->>A: clean up, check the docs, close
```

## Order makes it reviewable

- The tasks of a feature are sub-issues in **working order**: the order they are created, worked on and closed.
- Pull requests follow the same order: opened, finished and merged **one after the other**.
- Each pull request is one block you can read alone.

Reading the issues of a feature from top to bottom tells its whole story.

## When no person is there

Sometimes the person is away for a few hours or a night, or a run is meant to be fully automatic. The work does not stop and wait. A **human agent** stands in for the person.

**When it steps in**

- The person says "I am away until 9:00": the orchestrator sets an absence window. While it runs, every open question goes to the human agent.
- A run started as fully automatic (the `Mode=Auto` setting).
- When the person is back, questions go to the person again.

**What it does**

- Answers the questions the orchestrator would ask the person: options, a recommendation, a choice.
- For hard design questions the orchestrator can also ask a stronger **advisor** model (for example Fable). Its answers are recorded the same way.
- Takes the recommended option unless the project rules or an earlier decision say otherwise.
- Thinks like a careless user: every test case must work, nothing may behave unpredictably.
- Writes each answer into the issue it belongs to, marked "Decided by the human agent".
- Asks back when the question is unclear, instead of guessing.
- Accepts REVIEW PLAN, REVIEW TASKS and REVIEW FEATURE with a note, but only in a fully automatic run. While the person is only away, these three wait for them.
- FEEDBACK does not wait: while the person is away, the AI reviewers decide on each task.
- Walks the same chain, issue by issue. Nothing is skipped because nobody watches.
- Looks ahead before each freeze: what is usual in other engines and C#, what is practical, what a careless user does, what is missing. Every gap is the next question.
- Keeps an API and its UI in one feature. Example: the duration `TimeSpan` and its control `TimeSpanPicker` ([#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966)).
- Turns any other neighbour idea into its own feature. Example: `Stopwatch` ([#942](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/942)).

**What it never does**

- Publish a release, delete something for good, or change a decision the person froze.
- Loosen a test to make it pass.

It follows the same rule we ask of everyone, KISS: short, simple, direct, no filler, bullets over walls of text.

The person can reopen any of its answers later.

## The Action-Decision-Dashboard

Every answered question lands on one page, the **Action-Decision-Dashboard**. After an autonomous run, the person reads it and sees what was decided, by whom, and where.

| Date + time | Decided by | Question | Decision / answer | Issue | MR/PR |
|---|---|---|---|---|---|
| when | who: the person, the human agent, the advisor model (for example Fable), the orchestrator, or an agent named by its type | what was asked | what was chosen | the issue that records it | the pull request that builds it |

- Newest decisions first, with a search box and a filter by who decided.
- Decisions made without the person stand out in color, so they are easy to check.
- Each decision is also written into its issue; the dashboard is the overview, the issue is the record.
- It is kept up to date after every answer, also for the person's own answers in the chat.
- It is a private page for the person, styled like the Godot editor. It is not published on this wiki.

## How the texts are written

Every issue and every pull request:

- follows the **template** of its type (built like the Godot proposal and bug report templates),
- has a title of the form `TYPE symbol Title`, for example `CONTRACT 🤝 Name the API of DataTableReader` (all types: [Issue Symbols](Issue-Symbols)),
- is short and direct: bullets and small paragraphs, no filler, one thread from top to bottom,
- asks a question where something is open, instead of hiding it.

A reader who knows Godot should understand any issue without opening the code.

## In short

| | 1 · Feature planning | 2 · Task planning | 3 · Task implementation | 4 · Task validation | 5 · Feature validation | 6 · Feature completion |
|---|---|---|---|---|---|---|
| Question | What and why? | In which steps? | Build it. | Is this task right? | Does it all work together? | Is anything left over? |
| Starts when | the person picks the feature | REVIEW PLAN is Done | REVIEW TASKS is Done, or the last task is merged | the task is done | no task is left | REVIEW FEATURE is Done |
| Output | finished issues, planned wiki pages | the ordered list of tasks | one pull request per task | findings, then the merge | findings, measurements | checked docs, closed feature |
| Issues | one per step | REVIEW TASKS with the list | one TASK per pull request | the same TASK, as a checklist | one per step | FINALIZE with a checklist |
| Person | decides in an interview, approves the plan | approves the list | watches | tries each task: FEEDBACK | approves the feature | watches |
| Person is away | human agent answers, REVIEW PLAN waits | REVIEW TASKS waits | runs on its own | AI reviewers decide | REVIEW FEATURE waits | runs on its own |

Every decision, by anyone, is on the [Action-Decision-Dashboard](#the-action-decision-dashboard).

See also: [Develop a feature from A to Z](How-To-Develop-A-Feature) for the technical steps (branch, build, tests, merge) and [Issue Symbols](Issue-Symbols) for all title prefixes.
