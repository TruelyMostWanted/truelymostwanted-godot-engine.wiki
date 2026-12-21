# AI-Agent Strategy: Issue-Splitting for Human In The Loop Review Control

How this project lets AI agents do most of the work while a person stays in control of every decision that matters.

The idea in one sentence: **split each feature into small issues, decide everything on paper first, and review the result against that paper.**

<!-- toc -->
**Contents**

1\. [Why split at all](#why-split-at-all)<br>
2\. [Workflow, pipeline, step, gate](#workflow-pipeline-step-gate)<br>
3\. [The three levels](#the-three-levels)<br>
4\. [The three chapters of a feature](#the-three-chapters-of-a-feature)<br>
&emsp;4.1\. [Chapter 1 · Planning: what and why, on paper](#chapter-1--planning-what-and-why-on-paper)<br>
&emsp;4.2\. [Chapter 2 · Implementation: build what was planned](#chapter-2--implementation-build-what-was-planned)<br>
&emsp;4.3\. [Chapter 3 · Validation: prove it and polish it](#chapter-3--validation-prove-it-and-polish-it)<br>
5\. [Who leads](#who-leads)<br>
6\. [Order makes it reviewable](#order-makes-it-reviewable)<br>
7\. [When no person is there](#when-no-person-is-there)<br>
8\. [The Action-Decision-Dashboard](#the-action-decision-dashboard)<br>
9\. [How the texts are written](#how-the-texts-are-written)<br>
10\. [In short](#in-short)<br>
11\. [Proposal: six phases](#proposal-six-phases)
<!-- /toc -->

## Why split at all

An agent that gets "build feature X" in one go decides hundreds of things alone: names, data, UI, edge cases. You see them for the first time in a 3000-line pull request. Nobody reviews that well.

So we split:

- **Decisions** are made early, in short issues a person can read in two minutes.
- **Building** follows those decisions and adds none of its own.
- **Reviews** have something to check against: the decisions.

You review ten small things at the right moment instead of one huge thing too late.

## Workflow, pipeline, step, gate

These words mean the same everywhere in this project:

| Word | What it means | Example |
|---|---|---|
| **Workflow** | The whole way of one feature, from the idea to the checked result. It runs through three pipelines. | Plan Pipeline → Code Pipeline → Validate Pipeline |
| **Pipeline** | One chapter, done from the first to the last step by one agent in one session. Several features can run through a pipeline at the same time. | the Plan Pipeline of `TimeSpan` |
| **Step** | One issue of a pipeline. It takes the result of the step before and has one role. | DATAMODEL 🔢 |
| **Gate** | A point that opens only with a yes. | REVIEW PLAN 📝 between planning and building |
| **Orchestrator** | The AI that starts the agents, publishes their texts, builds and merges. It writes no feature itself. | starts 8 Plan Pipelines in parallel |
| **Role agent** | An AI with one job and fixed rules. In a pipeline one agent takes the roles one after the other. | researcher, code reviewer |
| **Human in the loop** | A person decides at the gates. This is the normal case. | you set REVIEW PLAN to Done |
| **Autonomous mode** | Nobody is there and the person allowed it, for example over night. The AI opens the gates itself and leaves a note. | `Mode=Auto` |

```mermaid
flowchart LR
    subgraph W["Workflow of one feature"]
        direction LR
        PP["Plan Pipeline<br>BRAINSTORM to DOCS"] --> G{"Gate<br>REVIEW PLAN 📝"}
        G -->|"Done"| CP["Code Pipeline<br>CODE, ASSET, UI"]
        G -.->|"change it"| PP
        CP --> VP["Validate Pipeline<br>PLAYTEST to FINALIZE"]
    end
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    class PP,G plan
    class CP build
    class VP check
```

## The three levels

```mermaid
flowchart TD
    T["TRACKER ⏱️<br>one version: goal, date"] --> F1["FEATURE 📦 1"] & F2["FEATURE 📦 2"] & F3["EPIC 🧩 3"]
    F1 --> P["Chapter 1 · Planning<br>what and why, on paper"]
    P -->|"plan approved by the person"| I["Chapter 2 · Implementation<br>build it"]
    I -->|"merged, PR by PR"| V["Chapter 3 · Validation<br>prove it and polish it"]
    V -.->|"checked against"| P
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class T,F1,F2,F3 top
    class P plan
    class I build
    class V check
```

The colors stay the same on this page: 🟦 planning, 🟩 implementation, 🟧 validation.

| Level | What it is | Done when |
|---|---|---|
| **Tracker** | One version. Goal, date, the features in order. It mirrors the milestone. | All its features are closed. |
| **Feature / Epic** | One goal in plain words: what a user can do afterwards. It tracks its tasks. | All its tasks are closed. |
| **Task** | One small piece of work. Everything below a feature is a task. | Its checklist is ticked. |

Feature 2 and Epic 3 look exactly like Feature 1 inside. An epic is a feature that is too big for one short text.

## The three chapters of a feature

Think of a C++ class: first you **declare** it, then you **define** it, then you **test** it.

### Chapter 1 · Planning: what and why, on paper

The **Plan Pipeline**: nine steps, the last one is the gate to chapter 2.

```mermaid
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
    RP -->|"Done"| GO["Chapter 2"]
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
| REVIEW PLAN 📝 | Does the human approve it? | Yes or no to the whole plan. Marking the issue as Done is enough, then chapter 2 starts. | Person |

**After the research there are two ways:**

- The feature exists already: the issue links it and the feature is closed.
- Parts exist: they go into the concept, so nothing is built twice.

**Requirements come before the concept**, because the concept is the answer to them. Example:

| REQ | What must be true | Proof | Decided in |
|---|---|---|---|
| REQ-1 | Cancelling a save leaves the old file unchanged | unit test | link to the answer |
| REQ-2 | Loading a large file shows its progress | playtest | link to the answer |

Each task names the numbers it fulfils. Chapter 3 ticks them off one by one. The requirements are also the place where the decisions about **what** the feature does are kept: each row links the question and the answer behind it. Decisions about **how** it is solved are in the concept.

**The concept bundles three parts, and you can start with any of them.** Begin with the one you already have an idea for:

| You already have | Order |
|---|---|
| a rough idea of the classes | CONTRACT → DATAMODEL → MOCKUP |
| an idea of the design | MOCKUP → CONTRACT → DATAMODEL |
| an idea of the data | DATAMODEL → CONTRACT → MOCKUP |

A later part may change an earlier one. So the three are finished together, once they fit. Then all of it goes into the wiki through the docs.

**The plan ends with a review by a person.** REVIEW PLAN is the last issue of the chapter:

- It holds only two lists of links: the issues of the chapter and the wiki pages. No summary, so every reviewer opens them and looks at the work itself.
- **Marking the issue as Done is enough.** No comment, no tick and no message in the chat is needed. The whole plan is approved then, and the AI starts to build without asking again.
- The person wants a change: the issue it belongs to is changed, REVIEW PLAN stays open.
- In a fully automatic run the AI accepts it itself and leaves a note: "Automatically accepted by the AI agent in autonomous mode."

**What lives where:**

- The wiki holds the class pages of the contract and the guide. Until release they carry a status: 🟡 Planned, then 🔵 Frozen. The contract issue only links them.
- Everything else is the text of its own issue. The text is what holds now, the comments show how it came to that.

The AI **interviews** the person: one question at a time, in plain words, with options and a recommendation. In the contract every single name is asked and confirmed.

These texts are reviewed, by an AI reviewer and by the person. This is the only chapter where issue texts are reviewed.

### Chapter 2 · Implementation: build what was planned

The **Code Pipeline**: it starts when REVIEW PLAN is Done, and ends when every pull request is merged.

```mermaid
flowchart LR
    CO["CODE 💻<br>class + unit tests"] --> A["ASSET 🧱<br>icons, sounds, models"] --> U["UI 🎨<br>scenes"]
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    class CO,A,U build
```

| Issue | Question | What comes out | Who leads |
|---|---|---|---|
| CODE 💻 | Does the class do what its contract says? | One module of code: a server class, an API, logic or a data container, with its unit tests. | AI |
| ASSET 🧱 | Which images, sounds and models does it need? | One set of images, music, sound effects or 3D models, each with its license. | AI |
| UI 🎨 | Does the screen look and work like the mockup? | One UI module: a Control scene, saved as a PackedScene. | AI |

Rules of this chapter:

- A task only says: goal, links to chapter 1, checklist. **It decides nothing new**, so its text needs no review.
- The code tasks come from the contract: one task per class page, a class before the classes that use it.
- The unit tests come first: they fail, then the class is built until they pass. Both are in one pull request.
- One task, one branch, one pull request.
- Everything is clear before this chapter starts. No questions, no decisions, no changes while building.
- Only exception: a problem that the research and the concept could not show. The task stops, the chapter 1 issue is changed, then the task goes on.

### Chapter 3 · Validation: prove it and polish it

The **Validate Pipeline**: seven steps. It stops where the person plays and looks.

```mermaid
flowchart LR
    PT["PLAYTEST 🎮"] --> BF["BUGFIX 🔨"] --> PF["PERFORMANCE ⚡"] --> RV["REVIEW CODE 📝"]
    RV --> UX["UXREVIEW 👀"] --> IT["ITERATE 🔁"] --> FN["FINALIZE 🏁"]
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    class PT,BF,PF,RV,UX,IT,FN check
```

| Issue | Question | What comes out | Who leads |
|---|---|---|---|
| PLAYTEST 🎮 | Does it work when somebody uses it? | A report by the AI, then a list by the person. Two rounds, see below. | AI, then person |
| BUGFIX 🔨 | What is wrong, and why? | One issue per thing that is wrong, with its cause, its fix and a test. | AI |
| PERFORMANCE ⚡ | Is it fast and small enough? | A table: expected against measured. | AI |
| REVIEW CODE 📝 | Does the code match chapter 1? | Findings, then one round of fixes. | AI, then person |
| UXREVIEW 👀 | Does the UI match the mockup, and does it feel right? | Findings per screen: seen, wanted. | Person |
| ITERATE 🔁 | What does the person want to change after seeing it? | The change, and the updated docs. | Person |
| FINALIZE 🏁 | Is anything left over? | Cleanup, glossary, changelog line. The docs of chapter 1 checked against the result, with screenshots and numbers. | AI |

An iteration that changes how something works updates the docs in the same task.

The reviews do not ask "do I like this code?". They ask **"does this match chapter 1?"**: the names from the contract, the fields from the data model, every requirement number, every screen of the mockup. A difference is a finding, even if the code is good.

**The playtest in two rounds:**

1. The AI plays by script and writes a report: step, expected, seen.
2. The person plays and writes their own short list.

The person's list wins. No list from the person: the AI's list counts. Neither has one: done.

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
    loop rest of chapter 1, issue by issue
        O->>P: one question, options, recommendation
        P-->>O: decision
        O->>A: write the draft, review the text
        O->>O: set the issue to Done
    end
    O->>P: REVIEW PLAN, links to all issues and wiki pages
    P-->>O: Done, the plan is approved
    loop chapter 2, task by task
        O->>A: build task, open PR
        A-->>O: done
        O->>O: build, test, merge
    end
    O->>A: playtest, review against chapter 1
    O->>P: your playtest, your UI review
    P-->>O: list of changes
    O->>A: fix, finalize, check the docs
    O->>P: done, with the checked docs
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
- Accepts REVIEW PLAN with a note, but only in a fully automatic run. While the person is only away, it waits for them.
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

| | Chapter 1 · Planning | Chapter 2 · Implementation | Chapter 3 · Validation |
|---|---|---|---|
| Question | What and why? | Build it. | Is it what we planned? |
| Pipeline | Plan Pipeline | Code Pipeline | Validate Pipeline |
| Steps | BRAINSTORM, RESEARCH, REQUIREMENTS, CONCEPT, MOCKUP, DATAMODEL, CONTRACT, DOCS, REVIEW PLAN | CODE, ASSET, UI | PLAYTEST, BUGFIX, PERFORMANCE, REVIEW CODE, UXREVIEW, ITERATE, FINALIZE |
| Starts when | The person picks the feature | REVIEW PLAN is Done | All pull requests are merged |
| Output | Finished issues, planned wiki pages | Merged pull requests | Fixes, reviews, checked docs |
| Person | Decides in an interview, approves the plan | Watches | Plays, reviews, asks for changes |
| Person is away | Human agent answers, REVIEW PLAN waits | Human agent answers | Two AI playtests instead of one AI + one human |
| Autonomous mode | AI accepts REVIEW PLAN with a note | Runs on its own | Runs on its own |
| AI | Asks, researches, writes down | Builds | Tests, measures, reviews, checks the docs |
| Text review | Yes, also the planned wiki pages | No | Only pull request and wiki |
| Measured against | The goal of the feature | Chapter 1 | Chapter 1 |

Every decision, by anyone, is on the [Action-Decision-Dashboard](#the-action-decision-dashboard).

## Proposal: six phases

> 🟡 **Proposal, not decided yet.** It would replace the three chapters. The text above still holds.

### Workflow, phase, step, gate

These words mean the same everywhere in this project:

| Word | What it means | Example |
|---|---|---|
| **Workflow** | The whole way of one feature, from the idea to the closed feature. It runs through six phases. | the workflow of `TimeSpan` |
| **Phase** | One part of the workflow with one job: plan, build, check or finish. Phases 1, 2, 5 and 6 run once per feature, phases 3 and 4 once per round. | phase 3, task implementation |
| **Step** | One box of a phase. It takes the result of the step before and has one role. | DATAMODEL 🔢 |
| **Task** | One small part of the feature that a person can review. One task is one pull request. | the class `TimeSpan`, later its `TimeSpanPicker` |
| **Round** | One ping-pong of a task: phase 3 builds (ping), phase 4 sends findings back (pong). A task takes as many rounds as it needs. | round 2: 3 findings, 3 fixed |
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
    G2 -->|"yes"| P3["Phase 3 · Task implementation<br>SELECT NEXT TASK to BUILD"]
    P3 ==>|"ping"| P4["Phase 4 · Task validation<br>RUN TESTS to COMPARE WITH PLAN"]
    P4 ==>|"pong"| P3
    P4 --> G3{{"Gate<br>FEEDBACK"}}
    G3 -.->|"change it"| P3
    G3 -->|"yes: MERGE, next task"| P3
    P3 -->|"no task left"| P5["Phase 5 · Feature validation<br>PLAYTEST to UXREVIEW"]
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

### The six phases at a glance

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
| 3 · Task implementation | Build it. | per task | it builds |
| 4 · Task validation | Is this task right? | per task | the person says yes, the pull request is merged |
| 5 · Feature validation | Does it all work together? | once per feature | the person approves the feature |
| 6 · Feature completion | Is anything left over? | once per feature | the feature is closed |

How to read the diagrams:

- 🟦 planning, 🟩 building and finishing, 🟧 checking, 🟪 the person decides, ⬛ where you come from and where you go next.
- A solid arrow is the normal way. A dotted arrow is the way back.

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

This diagram is frozen: steps, order and questions stay as they are. Only the last box is new, it leads to phase 2.

### Phase 2: task planning

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 1<br>The plan is approved"] --> A["PLAN TASKS<br>In which small steps do we build it?"]
    NEW["From phase 5<br>Something is missing"] --> A
    A --> B["ORDER TASKS<br>Which task needs which?"]
    B --> R["REVIEW TASKS<br>Does the human approve the steps?"]
    R -->|"Done"| GO["Phase 3<br>Task implementation"]
    R -.->|"change it"| A
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class A,B plan
    class R person
    class IN,NEW,GO top
```

| Step | What comes out | Who leads |
|---|---|---|
| PLAN TASKS | The feature cut into tasks. One task is one topic, one kind (UI/UX, CODING or ART) and one pull request, small enough to review. | AI |
| ORDER TASKS | The list in working order: the class first, then the UI that uses it. | AI |
| REVIEW TASKS | Yes or no to the list. | Person |

### Phase 3: task implementation

This phase gives orders, not questions. Everything is decided in phase 1 and 2, here it is only done. Something is unclear or cannot work as planned: stop, change the text in phase 1 first, then go on.

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 2<br>The tasks are approved"] --> S["SELECT NEXT TASK"]
    MG["From phase 4<br>The last task is merged"] --> S
    S --> KU(["UI/UX"]) ---> U["UI 🎨"]
    S --> KC(["CODING"]) --> T["UNIT TESTS"] --> C["CODE 💻"]
    S --> KA(["ART"])
    KA ---> A2["2D 🖼️"] & A3["3D 🧊"] & AU["AUDIO 🔊"]
    S -->|"no task left"| P5["Phase 5<br>Feature validation"]
    U & C & A2 & A3 & AU --> TP["TEST PROJECT"]
    TP --> B["BUILD"]
    PO["From phase 4<br>Pong: findings"] --> X["FIX 🔨"]
    X --> B
    B -->|"it works: ping"| P4["Phase 4<br>Task validation"]
    B -.->|"it fails"| X
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef kind fill:#0b4a1e,stroke:#3fb950,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class S,T,C,A2,A3,AU,U,TP,B,X build
    class KU,KC,KA kind
    class IN,MG,P5,PO,P4 top
```

| Step | Order | What comes out |
|---|---|---|
| SELECT NEXT TASK | Take the first open one in the order. | The first open task of the list whose needed tasks are merged. Nobody picks freely. |
| UNIT TESTS | Write them from the CONTRACT and REQUIREMENTS. | Tests that fail until the code is there. |
| CODE 💻 | Build it exactly as the CONTRACT and DOCS say. | The part of the contract that belongs to this task, as working classes. |
| 2D 🖼️ | Make what the MOCKUP and DOCS show. | Icons, images or textures, each with its license. |
| 3D 🧊 | Make what the MOCKUP and DOCS show, for example in Blender over MCP. | Models, materials or animations, each with its license. |
| AUDIO 🔊 | Make what the DOCS describe. | Sounds or music, each with its license. |
| UI 🎨 | Build it exactly as the MOCKUP and DOCS show. | The screens of the mockup that belong to this task. |
| TEST PROJECT | Use it as the DOCS say, in GDScript and C#. | Examples and checks. Art is shown in a scene. |
| BUILD | Compile the code, import the art. | An engine and a test project that start. |
| FIX 🔨 | Fix every finding of the round. | All findings fixed together, in the same pull request. |

**Every task has one kind: UI/UX, CODING or ART.** It takes only its own way through the diagram. A feature that needs all three gets several tasks, and phase 2 puts them in order: a UI task comes after the code and the art it uses. The AI leads every step of this phase.

### Phase 4: task validation

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 3<br>Ping: it builds"] --> T["RUN TESTS<br>Is everything green?"]
    T --> P["PLAYTEST 🎮<br>Does it work when somebody uses it?"]
    P --> R["REVIEW CODE 📝<br>Is the code correct?"]
    R --> C["COMPARE WITH PLAN<br>Does it match contract and mockup?"]
    C -->|"nothing found"| F["FEEDBACK<br>What does the human want to change?"]
    C -.->|"findings of all steps"| X["Pong: phase 3<br>FIX, same task"]
    F -.->|"change it"| X
    F -.->|"the plan must change"| P1["Phase 1<br>Change the text first"]
    F -->|"nothing"| M["MERGE<br>One task, one pull request"]
    M --> GO["Phase 3<br>SELECT NEXT TASK"]
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class T,P,R,C,M check
    class F person
    class IN,X,P1,GO top
```

| Step | What comes out | Who leads |
|---|---|---|
| RUN TESTS | Unit tests and test project, all green, no errors in the console. | AI |
| PLAYTEST 🎮 | A report: step, expected, seen. A task without UI needs only the tests. | AI |
| REVIEW CODE 📝 | A list of mistakes in the code. | AI |
| COMPARE WITH PLAN | Every difference to requirements, mockup, data model and contract. | AI |
| FEEDBACK | Yes, or a list of changes. The person sees the task only when the AI found nothing more. | Person |
| MERGE | The merged pull request. | AI |

The same thing fails twice: the AI stops and asks.

### Phase 5: feature validation

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 3<br>No task left"] --> P["PLAYTEST 🎮<br>Do all tasks work together?"]
    P --> F["PERFORMANCE ⚡<br>Is it fast and small enough?"]
    F --> U["UXREVIEW 👀<br>Does it feel right?"]
    U -->|"nothing found"| R["REVIEW FEATURE<br>Does the human approve it?"]
    U -.->|"findings of all steps"| N["Phase 2<br>A new task"]
    R -.->|"change it"| N
    R -->|"Done"| GO["Phase 6<br>Feature completion"]
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class P,F,U check
    class R person
    class IN,N,GO top
```

| Step | What comes out | Who leads |
|---|---|---|
| PLAYTEST 🎮 | A report on the whole feature, from start to end. | AI |
| PERFORMANCE ⚡ | A table: expected against measured. | AI |
| UXREVIEW 👀 | Findings per screen: seen, wanted. Left out without UI. | AI |
| REVIEW FEATURE | Yes, or a list of changes. | Person |

### Phase 6: feature completion

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 5<br>The feature is approved"] --> A["CLEANUP<br>Is anything left over?"]
    A --> B["CHECK DOCS 📚<br>Do the docs match the result?"]
    B --> C["CHANGELOG<br>What is new for the user?"]
    C --> D["CLOSE 🏁<br>Is every issue closed?"]
    D --> GO["Next feature<br>of the tracker"]
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class A,B,C,D build
    class IN,GO top
```

| Step | What comes out | Who leads |
|---|---|---|
| CLEANUP | No leftover files, branches in order, glossary updated. | AI |
| CHECK DOCS 📚 | Guide and class pages match the result, with screenshots and numbers. | AI |
| CHANGELOG | One line for the release notes. | AI |
| CLOSE 🏁 | The closed feature with all its issues. | AI |

### Where does feedback go?

| What it is | Goes to |
|---|---|
| A bug, or not as planned | Phase 3, same pull request |
| A wish, the plan stays the same | Phase 3, same pull request |
| The plan must change | Phase 1: change the text, the person says yes, then phase 3 |
| A new idea | Phase 2: a new task at the end of the list |
| Something found in phase 5 | Phase 2: a new task |

---

See also: [Develop a feature from A to Z](How-To-Develop-A-Feature) for the technical steps (branch, build, tests, merge) and [Issue Symbols](Issue-Symbols) for all title prefixes.
