# Agentic AI Workflow: Full Agentic Development

> [!NOTE]
> **Draft.** This workflow is a proposal and not in use yet.

**Abstract.** Strong AI models can plan, build and check a whole feature alone. This page describes a workflow that lets them. The person still decides **what** is built: the AI plans every feature on paper, with pictures and docs, and nothing is built before the person approves it. From then on the AI works alone. It cuts the feature into tasks, builds them, tests them and merges them. Everything it does stays in small issues and pull requests, so the person can look it up, review it and complain at any time.

<!-- toc: manual -->
<!-- toc -->
**Contents**

1\. [Introduction](#1-introduction)<br>
&emsp;1.1\. [Motivation](#11-motivation)<br>
&emsp;1.2\. [The problem](#12-the-problem)<br>
&emsp;1.3\. [The idea](#13-the-idea)<br>
2\. [Basics](#2-basics)<br>
&emsp;2.1\. [Words you need](#21-words-you-need)<br>
&emsp;2.2\. [Why size matters](#22-why-size-matters)<br>
&emsp;2.3\. [GitHub rules](#23-github-rules)<br>
&emsp;2.4\. [Optimal pull request size for humans](#24-optimal-pull-request-size-for-humans)<br>
&emsp;2.5\. [What makes an AI expensive](#25-what-makes-an-ai-expensive)<br>
3\. [Methodology](#3-methodology)<br>
&emsp;3.1\. [Overview](#31-overview)<br>
&emsp;&emsp;3.1.1\. [Roles](#311-roles)<br>
&emsp;&emsp;3.1.2\. [Directors can do the work too](#312-directors-can-do-the-work-too)<br>
&emsp;&emsp;3.1.3\. [Alone or in parallel?](#313-alone-or-in-parallel)<br>
&emsp;&emsp;3.1.4\. [Two limits for directors](#314-two-limits-for-directors)<br>
&emsp;&emsp;3.1.5\. [Nobody checks their own work](#315-nobody-checks-their-own-work)<br>
&emsp;3.2\. [Phase 1: feature planning](#32-phase-1-feature-planning)<br>
&emsp;&emsp;3.2.1\. [How to read a plan](#321-how-to-read-a-plan)<br>
&emsp;&emsp;3.2.2\. [The four comments](#322-the-four-comments)<br>
&emsp;&emsp;3.2.3\. [Questions and decisions](#323-questions-and-decisions)<br>
&emsp;&emsp;3.2.4\. [Why numbered requirements?](#324-why-numbered-requirements)<br>
&emsp;3.3\. [Phase 2: autonomous delivery](#33-phase-2-autonomous-delivery)<br>
&emsp;&emsp;3.3.1\. [A fresh agent for a fresh task](#331-a-fresh-agent-for-a-fresh-task)<br>
&emsp;&emsp;3.3.2\. [What is in a task?](#332-what-is-in-a-task)<br>
&emsp;&emsp;3.3.3\. [Why a second look?](#333-why-a-second-look)<br>
&emsp;&emsp;3.3.4\. [One build for several features](#334-one-build-for-several-features)<br>
4\. [What the AI may decide](#4-what-the-ai-may-decide)<br>
5\. [The report](#5-the-report)<br>
6\. [Reviewing afterwards](#6-reviewing-afterwards)
<!-- /toc -->


## 1. Introduction

### 1.1. Motivation

Today's strong AI models do more than write code. They read a whole engine, plan a feature, build it, test it and explain it. If a person has to say yes to every small step, the AI waits most of the time, and the person spends the day clicking.

We want to use what these models can do. And we still want to say at the end: this is our project, we know what is in it and why.

---

### 1.2. The problem

Letting the AI simply run does not work either. "Build feature X" ends in three ways we know too well:

- **The wrong thing.** The AI decides hundreds of details alone: names, looks, edge cases. You see them when everything is finished.
- **A black box.** One huge pull request that nobody reads, and nobody can say later why something was built that way.
- **Wasted work.** Many agents read the same texts again and again, check each other, and the bill grows faster than the feature.

---

### 1.3. The idea

**Decide once, early, and on things you can judge.** You see pictures of the finished feature, the docs you will use, and a list of what it must do. If that is right, you say yes. If not, only paper has to change.

After that the AI works like a small company:

- **Clear jobs.** Every agent has one, and nobody checks their own work.
- **Small steps.** Every task is an issue and a pull request that a person can read.
- **An open book.** Every question, every decision and every measurement is written down.
- **As little effort as possible.** Scripts do what scripts can do, and an agent reads only what it needs.

So you give away the work, but not the control. You can look at any part later, complain, and it gets fixed.

---

## 2. Basics

Five things that the rest of this page builds on.

---

### 2.1. Words you need

| Word | Meaning |
|---|---|
| **Feature** | Something a user can do afterwards, for example pick a date. |
| **Task** | One small part of a feature. One task is one issue and one pull request. |
| **Pull request** | The changes of one task, shown line by line, so that anyone can read them. |
| **Agent** | An AI with one job. It starts with an empty memory and knows only what it reads. |
| **Gate** | A point where the work waits for the yes of a person. |

---

### 2.2. Why size matters

The size of a task decides almost everything that comes later:

- **You can read it.** A small pull request gets read, a huge one gets waved through. The AI works alone here, so your look afterwards has to be easy.
- **Mistakes are easier to find.** If something breaks, there is little code to search and little to take back.
- **The agent stays focused.** A small task fits into its memory together with the code around it.
- **It can be planned.** The sizes tell the development director whether one developer is enough: [Alone or in parallel?](#313-alone-or-in-parallel)

But one topic stays together. A task is never cut in the middle of a thought just to reach a number.

---

### 2.3. GitHub rules

Everything happens on GitHub: an **issue** says what is wanted, a **branch** holds the work, and a **pull request** shows what changed.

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

*`main` stands for our main branch `truely-godot-engine`. The numbers of the tasks are examples.*

**Issues**

- **No work without an issue.** The FEATURE is the parent, and its steps and tasks are sub-issues in working order.
- **The issue text is always up to date.** Decisions go into the text of the issue, not into the discussion below. The only exception are [the four comments](#322-the-four-comments) of a FEATURE.
- **A label shows the size** of every task, from `merge-request: xs` to `merge-request: xxl`. First it is an estimate, after the merge the real size.

**Branches**

- **Names:** `<issue number>-<kind>-<short name>`, for example `920-feature-date-time`.
- **Every feature has one branch, and every task has its own**, which starts from the branch of the feature.
- **The main branch gets only finished features.** No task goes there directly.
- **No branch is ever deleted.**

**Pull requests**

- **One task, one pull request, one topic.** It links its issue.
- **A task is squashed** into the branch of its feature: one task becomes one commit.
- **A finished feature gets a merge commit** into the main branch. So every task stays visible, and one command takes back the whole feature.

More about it, with every step: [How the branches work](Agentic-AI-Workflow#how-the-branches-work)

---

### 2.4. Optimal pull request size for humans

An AI reads 3000 lines at once. You do not. So the limits are made for people:

| Size | Changed lines of code | Code files | What it means |
|---|---|---|---|
| 🟪 **XS** | up to 150 | up to 4 | Very relaxed. |
| 🟦 **S** | up to 250 | up to 8 | Relaxed. |
| 🟩 **M** | up to 500 | up to 12 | **Just right.** |
| 🟨 **L** | up to 800 | up to 18 | Still fine. |
| 🟧 **XL** | up to 1200 | up to 24 | Only with one sentence why it cannot be split. |
| 🟥 **XXL** | more | more | Too big: split it. |

- **Planned:** at most 600 lines. The aim is 🟩 **M**, because code always grows a little while it is built.
- **While building:** at 800 lines or 18 code files the AI stops and splits the task itself.
- **Only code counts.** Images, sounds, scenes, unit tests and docs do not. The exact rules: [How big should a pull request be?](Agentic-AI-Workflow#how-big-should-a-pull-request-be)

---

### 2.5. What makes an AI expensive

Writing code is the smaller part. **Reading costs more:** with every step an AI goes through its whole memory again. When we measured one day of work on this engine, about three quarters of the cost of the agents was reading.

Three habits follow from that:

- **Fresh agents.** A long memory makes every step more expensive. So a new agent takes over before it gets too long.
- **Short, complete texts.** An agent gets one text with everything it needs, instead of ten pages to search through.
- **Scripts first.** Whatever a script can count, compile or compare, no agent does.

---

## 3. Methodology

This chapter shows how the work is done: first the whole way in one picture and who takes part, then the two phases step by step.

---

### 3.1. Overview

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

#### 3.1.1. Roles

The agents work in departments, like a small company. Four of them have a director. Every agent has one job and loads only what this job needs. An agent without work is never started: a feature without sounds has no audio artist.

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 14, "rankSpacing": 40, "padding": 6, "wrappingWidth": 220}}}%%
flowchart LR
    O["Orchestrator"] --> FD["Planning<br>Feature director"] & DD["Development<br>Development director"] & AD["Art<br>Art director"] & TD["Quality Assurance (QA)<br>QA director"] & SU["Service"]
    FD --> FP["Feature planner"] & UX["UI/UX designer"] & TP["Task planner"]
    DD --> DV["Developer<br>1 to 5 at the same time"]
    AD --> A2["2D artist"] & A3["3D artist"] & AU["Audio artist"]
    TD --> UT["Unit tester"] & RE["Reviewer"] & PT["Playtester"] & FI["Finalizer"]
    SU --> MI["Mimic"] & RP["Reporter"] & AN["Analyzer"]
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef art fill:#8a3ffc,stroke:#4c1d95,color:#ffffff
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class O,SU,MI,RP,AN top
    class FD,FP,UX,TP plan
    class DD,DV build
    class AD,A2,A3,AU art
    class TD,UT,RE,PT,FI check
```

| Department | Led by | What it delivers |
|---|---|---|
| **Planning** | Feature director | A plan the person can approve, and complete tasks. |
| **Development** | Development director | Code, user interfaces, scenes, fixes. |
| **Art** | Art director | Icons, images, models and sounds in one style. |
| **Quality Assurance (QA)** | QA director | A feature that is really green. |
| **Service** | nobody | Reports, numbers and help where it is needed. |

The **orchestrator** stands above them. It starts the directors, publishes the texts, merges finished features and keeps the overview over all of them. It writes no feature itself.

<details>
<summary><b>Compared with Scrum</b></summary>

| Scrum | Here |
|---|---|
| Product owner | The person. The feature director prepares the decisions. |
| Scrum master | The orchestrator |
| Developers | The developers and the artists |
| Sprint | About five features with one common build |
| Sprint review | The report, and every comment of the person afterwards |

</details>

**Who does what**

| Agent | What it does | When | Model to start with |
|---|---|---|---|
| **Feature director** | Leads the plan from the wish to the finished tasks, talks with the person, keeps texts, pictures and tasks free of contradictions. | once per feature | Fable |
| Feature planner | Writes the FEATURE with its four comments, and the DOCS: class pages and guide. | once per feature | Fable |
| UI/UX designer | Draws the MOCKUP: every state, spacing, texts, keyboard and gamepad, accessibility. Later compares the screenshots with it. | feature with a user interface | Opus |
| Task planner | Cuts the feature into tasks and writes each one completely. | once per feature | Fable |
| **Development director** | Decides how the tasks are built: alone, or by several developers at the same time. Keeps the order, solves conflicts, merges the tasks into the feature branch one after another. | once per feature | Opus |
| Developer | Does the part it is given: code, unit tests, nodes, scenes, files, or a BUGFIX. | per task | Opus, small tasks Sonnet |
| **Art director** | Leads the ART tasks and checks that everything fits together. Writes the style guide of the project with the person. | feature with ART | Opus |
| 2D artist | Icons and images. | per ART task | Opus |
| 3D artist | Models, materials and animations. | per ART task | Opus |
| Audio artist | Music and sounds. | per ART task | Opus |
| **QA director** | Leads everything after the last task. Collects all findings in one list for the developer, and says when a feature is green. | per common build | Opus |
| Unit tester | Finds out why a unit test is red. Finds tests that are missing or can never turn red. | per common build | Opus |
| Reviewer | Reads the whole feature once. | once per feature | Fable |
| Playtester | Finds out why a playtest is red. | only when a script reports red | Sonnet |
| Finalizer | Checks the docs, writes the line for the release notes, closes the feature. | once per feature | Sonnet |
| Mimic | Plays any other role. For the rare case that fits nowhere, or several small jobs in one go. | when needed | like the role it plays |
| Reporter | Tells the person what is finished, what is still red, and what the AI decided alone. Also writes the release notes. | after each feature, and when asked | Sonnet |
| Analyzer | Explains where tokens, money and time went, and what could be cheaper. | after each common build, and when asked | Opus |

*The models are a first guess. The first features built this way will show which ones are good enough.*

#### 3.1.2. Directors can do the work too

A director may start the agents of its department, or play their roles itself, like a mimic.

- **Small job:** the director does it alone. That saves a handover, and nobody has to read the same texts again.
- **Big job:** the director starts the agents and puts the results together.

#### 3.1.3. Alone or in parallel?

The development director looks at each case and chooses:

| Case | Who builds it |
|---|---|
| A small task, or several small ones that belong together | The director or one developer, everything one after another. |
| A bigger task | Two developers: one writes the code, the other one the unit tests at the same time. The tests follow the DOCS and the requirements, so they do not need the code. |
| Several tasks that need nothing from each other and change different files | Up to five developers, one task each. |
| A task that needs the class of another one, for example a scene with a new node | It waits. |

- **Parallel is faster, not cheaper.** Every developer has to read first. So it is used when time matters or when a second view makes the result better.
- **Everyone has their own folder and branch.** Building happens at the same time, merging always one after another.
- **One task stays one pull request**, also when two developers worked on it.
- **The computer sets the limit.** Never more developers than memory, processor and usage limits allow.

#### 3.1.4. Two limits for directors

The QA director never repairs code, that is the job of the developer. And the review is always done by a fresh reviewer.

#### 3.1.5. Nobody checks their own work

| Made by | Checked by |
|---|---|
| Planning | the person, at APPROVE FEATURE |
| Developer | scripts, then the reviewer |
| Artists | the art director |
| Art director, when it did the work itself | the UI/UX designer, sounds by the person |
| Finished user interface | a fresh UI/UX designer, against the MOCKUP |
| Mimic | anyone but itself |

More rules for everybody:

- **Scripts check, agents explain and repair.**
- **The style guide belongs to the person.** It counts only after their yes. Where Godot already has a style, for example for editor icons, that one is used.
- **Sounds are judged by ear.** The AI can check volume, length and clean loops. Whether it sounds good, the person decides.
- **Bad news first.** The reporter puts what is red or untested at the top.
- **Every agent notes the source and license** of an image, a model or a sound it did not make itself.

---

### 3.2. Phase 1: feature planning

> **Runs:** once per feature · **Leads:** AI, the person decides · **Ends with:** APPROVE FEATURE

**What do we want, and how will it look and feel?** The AI does the thinking and writes it down. The person looks at three things: the requirements, the pictures and the docs.

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    F["FEATURE 📦<br>What do we want?"] --> B["BRAINSTORM 🧠<br>What comes to mind?"]
    subgraph CO["Four comments under the FEATURE"]
        B --> R["RESEARCH ✒️<br>What does already exist?"]
        R -->|"nothing, or only parts"| RQ["REQUIREMENTS ✅<br>What does it need to pass?"]
        RQ --> C["CONCEPT 💡<br>How does it work?"]
    end
    R -->|"all of it exists"| X["Feature closed,<br>with a link to what exists"]
    C --> M["MOCKUP 📐<br>How does it look?"]
    M --> D["DOCS 📚<br>How do you use it?"]
    D --> G["APPROVE FEATURE 📝<br>Does the human approve it?"]
    G -->|"Done"| GO["Phase 2<br>Autonomous delivery"]
    G -.->|"change it"| RQ
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef look fill:#0a3069,stroke:#54aeff,color:#ffffff
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class B,R,RQ,C plan
    class M,D look
    class G person
    class F,X,GO top
```

| Step | Lives in | Who | What comes out | The person |
|---|---|---|---|---|
| FEATURE 📦 | issue | feature director, with the person | One goal in plain words, and the table of [questions and decisions](#323-questions-and-decisions). | gives the goal |
| BRAINSTORM 🧠 | comment 1 | feature planner | Ideas, sorted into must, nice and out, and the questions that are still open. | can skip it |
| RESEARCH ✒️ | comment 2 | feature planner | Classes and APIs that already help. | can skip it |
| REQUIREMENTS ✅ | comment 3 | feature planner | Numbered sentences in user words, each with its proof. | **reads it** |
| CONCEPT 💡 | comment 4 | feature planner | The way it works, the data it stores, the platforms it cannot run on. | can skip it |
| MOCKUP 📐 | issue | UI/UX designer | A finished picture of every screen in every state. | **looks at it** |
| DOCS 📚 | issue | feature planner | The class pages with every public name, and the guide, both in the wiki. | **reads it** |
| 🟪 APPROVE FEATURE 📝 | issue | the person | Yes, or a list of changes. | **decides** |

- **No screen, no MOCKUP.** A feature without a user interface goes straight from the CONCEPT to the DOCS.
- **The docs are the contract.** They are written before the code. What stands on a class page is built exactly like that.
- **The files are not planned here.** Each task of phase 2 names the files it changes.
- **A question only the person can answer** is asked at once, with a recommendation. Everything else the AI decides and writes down.

With the yes, the plan is frozen. The AI cannot give this yes itself.

#### 3.2.1. How to read a plan

Three looks are enough to decide. APPROVE FEATURE links them in this order:

| Look at | Ask yourself |
|---|---|
| **1. MOCKUP** | How will it look? Can I picture it? |
| **2. DOCS** | Which classes and guides are there? Is this how I want to use it? |
| **3. REQUIREMENTS** | What is it supposed to do? Is something missing or wrong? |

Everything else is there to look things up.

#### 3.2.2. The four comments

BRAINSTORM, RESEARCH, REQUIREMENTS and CONCEPT are the thinking of the AI. They stand together under the FEATURE, so one page tells the whole story.

1. **Created at once.** Right after the FEATURE, the AI creates all four, in this order. They are always the first four comments.
2. **Exactly four.** The AI fills and changes them in place, never with a new comment. GitHub keeps every earlier version.
3. **Never deleted.** Not by the AI, and not when the feature is finished.
4. **Easy to find.** Each starts with its name as a heading, and the FEATURE links all four.

Every other comment is free for talking.

#### 3.2.3. Questions and decisions

Every question and its answer goes into **one table in the text of the FEATURE**, in both phases. This table is never lost: rows are added, but never deleted.

| Question | Decision | Decided by |
|---|---|---|
| Can a listener stop an event? | No. Every listener hears it. | me, 2026-12-19 |
| Which name does the helper class get? | `PickerNumberField`, it stays internal. | the AI, 2026-12-19 |

*The rows are examples.*

- **Decided by** shows at once what the person said and what the AI decided alone.
- **A changed mind** gets a new row that names the old one. So you can still see why something was different before.
- **Asked and not answered yet:** the row says "open", with the recommendation of the AI.
- **An answer from a chat or a comment** is copied into the table at once.
- The same rows stand on the [Action-Decision-Dashboard](Agentic-AI-Workflow#the-action-decision-dashboard), for all features together.

#### 3.2.4. Why numbered requirements?

The REQUIREMENTS are a short list: `REQ-1`, `REQ-2` and so on. Each one is a sentence that can be proven, for example "`from_hours(4)` shows 4 hours in the inspector".

- The tests take their expected values from this list and from the docs, never from the code. Otherwise a test only proves that the code does what the code does.
- The tasks, the second look and the playtest name the same numbers, so nothing is forgotten.
- That is why the person should read this list: a wrong value here is built and tested exactly as it stands.

---

### 3.3. Phase 2: autonomous delivery

> **Runs:** once per feature · **Leads:** AI alone · **Ends with:** the report to the person

**Build it, prove it, hand it over.** Nobody is asked, as long as the plan has the answer.

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    IN["From phase 1<br>The feature is approved"] --> A["PLAN TASKS<br>One issue per task, in working order"]
    A --> B["BUILD TASK<br>One, or several at the same time"]
    B --> C["CHECK TASK<br>Scripts: compile, hooks, size, names"]
    C -.->|"red"| B
    C -->|"green"| M["MERGE TASK<br>One pull request into the feature branch"]
    M -->|"next task"| B
    M -->|"no task left"| T["TEST RUN<br>Common build, all unit tests"]
    T --> L["SECOND LOOK<br>Another agent reads the whole feature"]
    L -->|"findings or red tests"| X["FIX 🔨<br>One round"]
    L -->|"nothing found"| P["PLAYTEST 🎮<br>All tests again, examples, screenshots"]
    X --> P
    P -.->|"findings"| X
    P -->|"all green"| F["FINISH 🏁<br>Check the docs, merge, close"]
    F --> R["Report to the person"]
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class A plan
    class B,M,X,F build
    class C,T,L,P check
    class IN,R top
```

| Step | Runs | Who | What comes out |
|---|---|---|---|
| PLAN TASKS | once per feature | task planner, or the feature director itself | One issue per task with everything needed to build it: requirements, signatures, files, tests, size. At most 600 lines each: [sizes](#24-optimal-pull-request-size-for-humans). |
| BUILD TASK | per task | led by the development director, for ART by the art director | The code with its unit tests and its class reference. |
| CHECK TASK | per task | scripts | The changed files compile, the pre-commit hooks pass, size, files and names match the task. |
| MERGE TASK | per task | script | One pull request, squashed into the feature branch. |
| TEST RUN | once for several features | scripts, led by the QA director | One full build and all unit tests. |
| SECOND LOOK | once per feature | reviewer | A list of mistakes. It knows which tests are red. |
| FIX 🔨 | one round | developer | A BUGFIX task with a test that shows each mistake. |
| PLAYTEST 🎮 | once for several features | scripts and the UI/UX designer for the screenshots, the playtester only when something is red | Examples in GDScript and C#, screenshots for the wiki, measurements. |
| FINISH 🏁 | once per feature | finalizer, then the reporter | Checked docs, a line for the release notes, the feature in the main branch. |

#### 3.3.1. A fresh agent for a fresh task

The plan is read once, to write the tasks. Each task is then built by a developer that reads only its task and the code. It is the same text a person reads.

- **When does a fresh one take over?** A director or developer goes on with the next task only while its memory is still small. The reason: [What makes an AI expensive](#25-what-makes-an-ai-expensive).
- **Several features at the same time:** each has its own branch.

#### 3.3.2. What is in a task?

A task is read by two: a person who wants to know what happens, and an agent that builds it. So the issue has two parts.

| Part | For | What is in it |
|---|---|---|
| **Top**, always visible | the person | The goal in one or two lines, the size, and what works afterwards. |
| **Details**, folded in | the agent | The requirements with their values, the signatures, the files, the tests, and what must be built before. |

The details are complete. The agent never has to open the plan to build the task.

#### 3.3.3. Why a second look?

Whoever writes the code overlooks their own mistakes, and an AI is no exception. So one other agent reads the whole feature once, after the unit tests.

For `TimeSpan` ([#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966)) this look found three mistakes that had to be fixed before the release, although every task had been checked. They were fixed in [#2398](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2398).

#### 3.3.4. One build for several features

A full build with all tests and playtests takes long and needs the whole computer. So it runs for about five features together, never per task.

- **Two stages.** First compile and unit tests. Then, after the second look and its fixes, a short build, all unit tests again and the playtests.
- **What belongs together is built together.** The features come from one group of the [planned version](Planned-Version-0.4.0#features), for example `TimeSpan`, then `DateTime`, then `Stopwatch`.
- **Red means:** the mistake becomes a BUGFIX task of its feature. The other features go on.
- **A feature reaches the main branch only when everything about it is green.** Tests are never loosened for that.

---

## 4. What the AI may decide

| Situation | What the AI does |
|---|---|
| The plan has the answer | Builds it exactly like that. |
| Which files and tasks are needed | Decides it in PLAN TASKS. |
| A small gap that nobody notices from the outside, such as an internal name | Decides, and writes it down. |
| A gap that changes the public API, the look or the behavior for the user | Asks the person, and goes on with another task meanwhile. |
| Two parts of the plan contradict each other | Asks the person. |
| The same thing fails twice | Stops this feature and reports. |

It never does these things alone:

- approve a feature
- publish a release
- change the frozen plan
- loosen or remove a test
- delete a branch, one of the four comments, or anything else for good

Every decision lands on the [Action-Decision-Dashboard](Agentic-AI-Workflow#the-action-decision-dashboard) and in its issue. With only one gate, the dashboard matters most to the person: it shows what was decided without them.

---

## 5. The report

At the end of a feature the person gets one page. It is written so that two minutes are enough:

1. **What is red, open or not tested**, with the reason. Nothing is hidden further down.
2. **Screenshots** next to the pictures of the MOCKUP.
3. **What the AI decided alone**, as rows of the table of questions and decisions.
4. **Measurements:** expected against measured.
5. **Links** to all pull requests with their sizes.

---

## 6. Reviewing afterwards

The work is done, but it is not carved in stone. The person can look at everything whenever they like.

| You want to know | Look at |
|---|---|
| What is finished? | The report |
| What did the AI decide alone? | The dashboard |
| How was one part built? | The pull request of the task |
| Does it look like the MOCKUP? | The screenshots in the PLAYTEST issue |
| Is it fast enough? | The table "expected against measured" |

**Something is wrong?** Write it as a comment, on the pull request or on the issue. The AI reads new comments at the start of every session and before every common build, and answers each one.

| What it is | What happens |
|---|---|
| A bug, or not as planned | The feature is opened again and gets a BUGFIX task. |
| A wish, the plan stays the same | A new task of the feature. |
| The plan was wrong | Phase 1 first: the text is changed, you approve it, then it is built. |
| You do not want the feature any more | One command takes back the whole feature: `git revert -m 1 <merge commit>`. |

---

**See also:** [Agentic Workflows](Agentic-Workflows) for the choice between the workflows · [Develop a feature from A to Z](How-To-Develop-A-Feature) for the technical steps · [Issue Symbols](Issue-Symbols) for all title prefixes
