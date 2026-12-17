# AI-Agent Strategy: Issue-Splitting for Human In The Loop Review Control

How this project lets AI agents do most of the work while a person stays in control of every decision that matters.

The idea in one sentence: **split each feature into small issues, decide everything on paper first, and review the result against that paper.**

<!-- toc -->
**Contents**

1\. [Why split at all](#why-split-at-all)<br>
2\. [The three levels](#the-three-levels)<br>
3\. [The three chapters of a feature](#the-three-chapters-of-a-feature)<br>
&emsp;3.1\. [Chapter 1 · Planning: what and why, on paper](#chapter-1--planning-what-and-why-on-paper)<br>
&emsp;3.2\. [Chapter 2 · Implementation: build what was planned](#chapter-2--implementation-build-what-was-planned)<br>
&emsp;3.3\. [Chapter 3 · Validation: prove it and polish it](#chapter-3--validation-prove-it-and-polish-it)<br>
4\. [Who leads](#who-leads)<br>
5\. [Order makes it reviewable](#order-makes-it-reviewable)<br>
6\. [When no person is there](#when-no-person-is-there)<br>
7\. [The Action-Decision-Dashboard](#the-action-decision-dashboard)<br>
8\. [How the texts are written](#how-the-texts-are-written)<br>
9\. [In short](#in-short)
<!-- /toc -->

## Why split at all

An agent that gets "build feature X" in one go decides hundreds of things alone: names, data, UI, edge cases. You see them for the first time in a 3000-line pull request. Nobody reviews that well.

So we split:

- **Decisions** are made early, in short issues a person can read in two minutes.
- **Building** follows those decisions and adds none of its own.
- **Reviews** have something to check against: the decisions.

You review ten small things at the right moment instead of one huge thing too late.

## The three levels

```mermaid
flowchart TD
    T["TRACKER ⏱️<br>one version: goal, date"] --> F1["FEATURE 📦 1"] & F2["FEATURE 📦 2"] & F3["EPIC 🧩 3"]
    F1 --> P["Chapter 1 · Planning<br>what and why, on paper"]
    P -->|"frozen by the person"| I["Chapter 2 · Implementation<br>build it"]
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

```mermaid
flowchart TD
    B["BRAINSTORM 🧠<br>what do we want?"] --> R["RESEARCH ✒️<br>does it exist already?"]
    R -->|"yes"| X["Feature closed,<br>with a link to what exists"]
    R -->|"no, or only parts"| RQ["REQUIREMENTS ✅<br>what must be true?"]
    RQ --> C["CONCEPT 💡<br>how does it work?"]
    C --> M["MOCKUP 📐"] --> D["DATAMODEL 🔢"] --> K["CONTRACT 🤝<br>class pages in the wiki"]
    K --> DC["DOCS 📚<br>guide in the wiki"]
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class B,R,RQ,C,M,D,K,DC plan
    class X top
```

No code is written here. Each issue answers one question and is frozen before the next one starts. It builds on the result of the one before.

| Issue | Question it answers | Who leads |
|---|---|---|
| BRAINSTORM 🧠 | What do we want? What must it do, what would be nice, what is out? | Person |
| RESEARCH ✒️ | Does it exist already, here, in Godot or elsewhere? Which classes and APIs help? | AI |
| REQUIREMENTS ✅ | What must be true in the end? Numbered, in user words, each with its proof. No solution yet. | Person |
| CONCEPT 💡 | How does it work, step by step? Which option do we take? | Person |
| MOCKUP 📐 | What does it look like, in every state? | Person |
| DATAMODEL 🔢 | Which data exists? Per struct a table (name, C++ type, bytes, description) and an example with real values. | Person |
| CONTRACT 🤝 | Which class does which job, and what is every method, signal, property and parameter called? | Person |
| DOCS 📚 | How does a user work with it, step by step? The guide, written before the code. | Person |

**After the research there are two ways:**

- The feature exists already: the issue links it and the feature is closed.
- Parts exist: they go into the concept, so nothing is built twice.

**Requirements come before the concept**, because the concept is the answer to them. Example:

| REQ | What must be true | Proof |
|---|---|---|
| REQ-1 | Cancelling a save leaves the old file unchanged | unit test |
| REQ-2 | Loading a large file shows its progress | playtest |

Each task names the numbers it fulfils. Chapter 3 ticks them off one by one.

**The concept has parts.** The concept says how it works. Mockup, data model and contract say it exactly. All of them lead to the docs.

**What lives where:**

- The wiki holds the class pages of the contract and the guide. Until release they carry a status: 🟡 Planned, then 🔵 Frozen. The contract issue only links them.
- Everything else is the text of its own issue. The text is what holds now, the comments show how it came to that.

The AI **interviews** the person: one question at a time, in plain words, with options and a recommendation. In the contract every single name is asked and confirmed.

These texts are reviewed, by an AI reviewer and by the person. This is the only chapter where issue texts are reviewed.

### Chapter 2 · Implementation: build what was planned

```mermaid
flowchart LR
    CO["CODE 💻<br>class + unit tests"] --> A["ASSET 🧱<br>icons, sounds, models"] --> U["UI 🎨<br>scenes"]
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    class CO,A,U build
```

| Issue | What is built |
|---|---|
| CODE 💻 | One module of code: a server class, an API, logic, a data container. Its unit tests are part of the same task. |
| ASSET 🧱 | Images, music, sound effects, 3D models, each with its license. |
| UI 🎨 | One UI module: a Control scene, saved as a PackedScene. |

Rules of this chapter:

- A task only says: goal, links to chapter 1, checklist. **It decides nothing new**, so its text needs no review.
- The code tasks come from the contract: one task per class page, a class before the classes that use it.
- The unit tests come first: they fail, then the class is built until they pass. Both are in one pull request.
- One task, one branch, one pull request.
- A gap in the plan is not filled by guessing. It goes back to the chapter 1 issue as a question.

### Chapter 3 · Validation: prove it and polish it

```mermaid
flowchart LR
    PT["PLAYTEST 🎮"] --> BF["BUGFIX 🔨"] --> PF["PERFORMANCE ⚡"] --> RV["REVIEW 📝"]
    RV --> UX["UXREVIEW 👀"] --> IT["ITERATE 🔁"] --> FN["FINALIZE 🏁"]
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    class PT,BF,PF,RV,UX,IT,FN check
```

| Issue | What happens | Who leads |
|---|---|---|
| PLAYTEST 🎮 | Two rounds, see below. | AI, then person |
| BUGFIX 🔨 | One issue per thing that is wrong. | AI |
| PERFORMANCE ⚡ | Measure: expected against measured. | AI |
| REVIEW 📝 | Code review. | AI, then person |
| UXREVIEW 👀 | Does the UI match the mockup, and does it feel right? | Person |
| ITERATE 🔁 | Changes the person wants after seeing it. | Person |
| FINALIZE 🏁 | Cleanup, glossary, changelog line. The docs of chapter 1 are checked against the result, screenshots and numbers are added. | AI |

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
        O->>P: is this right?
        P-->>O: frozen
    end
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
| Output | Frozen issues, planned wiki pages | Merged pull requests | Fixes, reviews, checked docs |
| Person | Decides, in an interview | Watches | Plays, reviews, asks for changes |
| Away? | Human agent answers | Human agent answers | Two AI playtests instead of one AI + one human |
| AI | Asks, researches, writes down | Builds | Tests, measures, reviews, checks the docs |
| Text review | Yes, also the planned wiki pages | No | Only pull request and wiki |
| Measured against | The goal of the feature | Chapter 1 | Chapter 1 |

Every decision, by anyone, is on the [Action-Decision-Dashboard](#the-action-decision-dashboard).

See also: [Develop a feature from A to Z](How-To-Develop-A-Feature) for the technical steps (branch, build, tests, merge) and [Issue Symbols](Issue-Symbols) for all title prefixes.
