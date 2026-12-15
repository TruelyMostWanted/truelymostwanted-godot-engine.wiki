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
7\. [How the texts are written](#how-the-texts-are-written)<br>
8\. [In short](#in-short)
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
    T["TRACKER ⏱️<br>one version: goal, date"]
    T --> F1["FEATURE 📦 1"]
    T --> F2["FEATURE 📦 2"]
    T --> F3["EPIC 🧩 3"]

    F1 --> P
    subgraph P["Chapter 1 · Planning (declaration)"]
        direction LR
        R["RESEARCH ✒️"] --> B["BRAINSTORM 🧠"] --> C["CONCEPT 💡"] --> M["MOCKUP 📐"] --> D["DATAMODEL 🔢"] --> K["CONTRACT 🤝"] --> TS["TESTS ✅"]
    end
    P -->|frozen by the person| I
    subgraph I["Chapter 2 · Implementation (definition)"]
        direction LR
        CO["CODE 💻"] --- UI["UI 🎨"] --- A["ASSET 🧱"]
    end
    I -->|merged, PR by PR| V
    subgraph V["Chapter 3 · Validation"]
        direction LR
        PT["PLAYTEST 🎮"] --> BF["BUGFIX 🔨"] --> PF["PERFORMANCE ⚡"] --> RV["REVIEW 📝"] --> UX["UXREVIEW 👀"] --> IT["ITERATE 🔁"] --> FN["FINALIZE 🏁"] --> DC["DOCS 📚"]
    end
    V -.->|"checked against"| P
```

| Level | What it is | Done when |
|---|---|---|
| **Tracker** | One version. Goal, date, the features in order. It mirrors the milestone. | All its features are closed. |
| **Feature / Epic** | One goal in plain words: what a user can do afterwards. It tracks its tasks. | All its tasks are closed. |
| **Task** | One small piece of work. Everything below a feature is a task. | Its checklist is ticked. |

Feature 2 and Epic 3 look exactly like Feature 1 inside. An epic is a feature that is too big for one short text.

## The three chapters of a feature

Think of a C++ class: first you **declare** it, then you **define** it, then you **test** it.

### Chapter 1 · Planning: what and why, on paper

No code is written here. Each issue answers one question and is frozen before the next one starts.

| Issue | Question it answers | Who leads |
|---|---|---|
| RESEARCH ✒️ | What exists already, here, in Godot and elsewhere? What is missing? | AI |
| BRAINSTORM 🧠 | What do we want? What must it do, what would be nice, what is out? | Person |
| CONCEPT 💡 | How does it work, step by step? Which option do we take? | Person |
| MOCKUP 📐 | What does it look like, in every state? | Person |
| DATAMODEL 🔢 | Which data exists? Fields, types, who owns it, what is saved? | Person |
| CONTRACT 🤝 | What is every class, method, signal, property and parameter called? | Person |
| TESTS ✅ | What must work? Written as cases: given, when, then. A plan, no test code. | Person |

From the brainstorm on, the AI **interviews** the person: one question at a time, in plain words, with options and a recommendation. In the contract every single name is asked and confirmed.

These texts are reviewed, by an AI reviewer and by the person. This is the only chapter where issue texts are reviewed.

### Chapter 2 · Implementation: build what was planned

| Issue | What is built |
|---|---|
| CODE 💻 | One module of code: a server class, an API, logic, a data container. Also the tests from the test plan. |
| UI 🎨 | One UI module: a Control scene, saved as a PackedScene. |
| ASSET 🧱 | Images, music, sound effects, 3D models, each with its license. |

Rules of this chapter:

- A task only says: goal, links to chapter 1, checklist. **It decides nothing new**, so its text needs no review.
- One task, one branch, one pull request.
- A gap in the plan is not filled by guessing. It goes back to the chapter 1 issue as a question.

### Chapter 3 · Validation: prove it and polish it

| Issue | What happens | Who leads |
|---|---|---|
| PLAYTEST 🎮 | Two rounds, see below. | AI, then person |
| BUGFIX 🔨 | One issue per thing that is wrong. | AI |
| PERFORMANCE ⚡ | Measure: expected against measured. | AI |
| REVIEW 📝 | Code review. | AI, then person |
| UXREVIEW 👀 | Does the UI match the mockup, and does it feel right? | Person |
| ITERATE 🔁 | Changes the person wants after seeing it. | Person |
| FINALIZE 🏁 | Cleanup, glossary, changelog line. | AI |
| DOCS 📚 | The wiki pages: a guide and one page per class. | AI, then person |

The reviews do not ask "do I like this code?". They ask **"does this match chapter 1?"**: the names from the contract, the fields from the data model, every case of the test plan, every screen of the mockup. A difference is a finding, even if the code is good.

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
    O->>A: research
    A-->>O: facts, gaps
    loop chapter 1, issue by issue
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
    O->>A: fix, finalize, write the wiki
    O->>P: read the wiki
```

## Order makes it reviewable

- The tasks of a feature are sub-issues in **working order**: the order they are created, worked on and closed.
- Pull requests follow the same order: opened, finished and merged **one after the other**.
- Each pull request is one block you can read alone.

Reading the issues of a feature from top to bottom tells its whole story.

## When no person is there

Sometimes the person is away, or a run is meant to be fully automatic. Then a **human agent** stands in. It reads the goal and the rules of the project and answers the interview in the person's place.

It has to follow the same rule we ask of everyone, KISS:

- Short, simple, direct.
- No filler words.
- Bullet points over walls of text.
- One clear thread, also in reviews.
- Asks back when something is unclear.

Each of its answers is marked as decided by the human agent. The person can reopen any of them later. Publishing a release always stays with the real person.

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
| Output | Frozen issues | Merged pull requests | Fixes, reviews, wiki |
| Person | Decides, in an interview | Watches | Plays, reviews, asks for changes |
| AI | Researches, asks, writes down | Builds | Tests, measures, reviews, documents |
| Text review | Yes | No | Only pull request and wiki |
| Measured against | The goal of the feature | Chapter 1 | Chapter 1 |

See also: [Develop a feature from A to Z](How-To-Develop-A-Feature) for the technical steps (branch, build, tests, merge) and [Issue Symbols](Issue-Symbols) for all title prefixes.
