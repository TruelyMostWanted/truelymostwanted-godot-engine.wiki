# Agentic AI Workflow: Full Agentic Development

> [!NOTE]
> **Draft.** This workflow is a proposal and not in use yet.

**Abstract.** You decide **what** is built, the AI does the rest. It plans a feature on paper, with pictures and docs. You approve the plan. Then the AI builds, tests and merges alone. All work stays in small issues and pull requests, so you can check it at any time.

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
&emsp;2.4\. [What makes an AI expensive](#24-what-makes-an-ai-expensive)<br>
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

Strong AI models can plan, build and test a whole feature. If you have to confirm every small step, the AI mostly waits and you mostly click.

We want to use what these models can do, and still know what is in our project and why.

---

### 1.2. The problem

"Build feature X" and let it run? That goes wrong in three ways:

- **The wrong thing.** The AI picks names, looks and edge cases alone. You notice at the end.
- **A black box.** One huge pull request that nobody reads.
- **Wasted work.** Many agents read the same texts and check each other. That gets expensive.

---

### 1.3. The idea

**Decide once, early, on things you can judge:** pictures, docs and a list of what the feature must do. Changing paper is cheap.

Then the AI works like a small company:

- **Clear jobs.** Nobody checks their own work.
- **Small steps.** Every task is a pull request you can read.
- **An open book.** Questions, decisions and measurements are written down.
- **Little effort.** Scripts do what scripts can do.

You give away the work, not the control.

---

## 2. Basics

### 2.1. Words you need

| Word | Meaning |
|---|---|
| **Feature** | Something a user can do afterwards, for example pick a date. |
| **Task** | One small part of a feature: one issue, one pull request. |
| **Pull request** | The changes of one task, line by line. |
| **Agent** | An AI with one job. It knows only what it reads. |
| **Gate** | The work waits for your yes. |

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
- Decisions go into the issue text, not into comments. Only exception: [the four comments](#322-the-four-comments) of a FEATURE.
- A label shows the size of a task, from `merge-request: xs` to `merge-request: xxl`. The issue keeps the estimate, the pull request gets the real size.

**Branches**

- Name: `<issue number>-<kind>-<short name>`, for example `920-feature-date-time`.
- Every feature has a branch. Every task has its own, which starts from it.
- Only finished features reach the main branch.
- No branch is ever deleted.

**Pull requests**

- One task, one pull request, one topic. It links its issue.
- A task is **squashed** into the feature branch: one task, one commit.
- A finished feature gets a **merge commit**. So one command can take it back.

---

### 2.3. Optimal pull request size for humans

An AI reads 3000 lines at once. You do not. Small pull requests help everyone:

- **You** really read them.
- **Mistakes** are easier to find and to take back.
- **The agent** keeps its focus.
- **The planning** gets easier: sizes show whether one developer is enough.

| Size | Changed lines of code | Code files | What it means |
|---|---|---|---|
| 🟪 **XS** | up to 150 | up to 4 | Very relaxed. |
| 🟦 **S** | up to 250 | up to 8 | Relaxed. |
| 🟩 **M** | up to 500 | up to 12 | **Just right.** |
| 🟨 **L** | up to 800 | up to 18 | Still fine. |
| 🟧 **XL** | up to 1200 | up to 24 | Only with one sentence why it cannot be split. |
| 🟥 **XXL** | more | more | Too big: split it. |

- **Planned:** at most 600 lines. Aim for 🟩 **M**, code always grows a little.
- **While building:** at 800 lines or 18 code files the AI stops and splits the task.
- **One topic stays together.** Never cut in the middle of a thought to reach a number.
- **Only code counts**, not images, sounds, scenes, unit tests or docs. [All rules](Agentic-AI-Workflow#23-optimal-pull-request-size-for-humans)

---

### 2.4. What makes an AI expensive

**Reading, not writing.** With every step an AI goes through its whole memory again. On the day we measured, reading was about three quarters of the cost of our agents.

- **Fresh agents** take over before the memory gets long.
- **One complete text** per agent, instead of ten pages to search.
- **Scripts** count, compile and compare. Agents do not.

---

## 3. Methodology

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

- **Phase 1 answers all questions.**
- **Phase 2 only translates.** The AI builds the plan and invents nothing.

#### 3.1.1. Roles

The agents work in departments. Every agent has one job. Without work it is not started: no sounds, no audio artist.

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

| Agent | Job | When | First model |
|---|---|---|---|
| **Orchestrator** | Keeps the overview, starts the directors, publishes texts, merges finished features. | always | Opus |
| **Feature director** | Leads the plan up to the finished tasks. Talks with you. | per feature | Fable |
| Feature planner | FEATURE, its four comments, DOCS. | per feature | Fable |
| UI/UX designer | MOCKUP. Later compares the screenshots with it. | with a user interface | Opus |
| Task planner | Cuts the feature into complete tasks. | per feature | Fable |
| **Development director** | Decides: alone or in parallel. Keeps the order, solves conflicts, merges tasks. | per feature | Opus |
| Developer | Code, unit tests, nodes, scenes, files, bugfixes. | per task | Opus, small tasks Sonnet |
| **Art director** | Leads the art, writes the style guide with you. | with ART | Opus |
| 2D artist | Icons and images. | per ART task | Opus |
| 3D artist | Models, materials, animations. | per ART task | Opus |
| Audio artist | Music and sounds. | per ART task | Opus |
| **QA director** | Collects all findings. Says when a feature is green. | per common build | Opus |
| Unit tester | Explains red unit tests. Finds missing and useless ones. | per common build | Opus |
| Reviewer | Reads the whole feature once. | per feature | Fable |
| Playtester | Explains red playtests. | only when red | Sonnet |
| Finalizer | Checks the docs, writes the release line, closes the feature. | per feature | Sonnet |
| Mimic | Plays any other role, for rare cases or several small jobs. | when needed | like its role |
| Reporter | Tells you what is finished, red, or decided alone. Writes the release notes. | per feature, or on request | Sonnet |
| Analyzer | Shows where tokens, money and time went. | per common build, or on request | Opus |

*The models are a first guess. The first features will show what is good enough.*

<details>
<summary><b>Compared with Scrum</b></summary>

| Scrum | Here |
|---|---|
| Product owner | You. The feature director prepares the decisions. |
| Scrum master | Orchestrator |
| Developers | Developers and artists |
| Sprint | About five features with one common build |
| Sprint review | The report and your comments |

</details>

#### 3.1.2. Directors can do the work too

- **Small job:** the director does it alone. That saves a handover.
- **Big job:** the director starts its agents and puts the results together.

#### 3.1.3. Alone or in parallel?

At the start of a feature the development director looks at the number and sizes of its tasks:

| The feature has | Who builds |
|---|---|
| Only 🟪 XS and 🟦 S tasks, together up to 1500 lines | **Alone:** one developer, one task after another |
| A chain, each task needs the one before | **Alone**, whatever the size |
| Several 🟩 M or 🟨 L tasks that need nothing from each other | **Team:** 2 to 5 developers, one task each |
| One bigger task by itself | **Two developers:** code and unit tests at the same time. The tests follow the docs and the requirements, not the code. |

*The numbers are a first guess. The first features will show better ones.*

- **The choice is written down** with its reason, in the table of the FEATURE. It can change later.
- **Parallel is faster, not cheaper.** Every developer has to read first.
- **Own folder, own branch.** Building in parallel, merging one after another.
- **One task stays one pull request**, even with two developers.
- **The computer sets the limit:** memory, processor and usage.

#### 3.1.4. Two limits for directors

- The QA director never repairs code. Developers do.
- The review is always done by a fresh reviewer.

#### 3.1.5. Nobody checks their own work

| Made by | Checked by |
|---|---|
| Planning | You, at APPROVE FEATURE |
| Developer | Scripts, then the reviewer |
| Artists | Art director |
| Art director | UI/UX designer, sounds by you |
| Finished user interface | A fresh UI/UX designer, against the MOCKUP |
| Mimic | Anyone but itself |

- **The style guide needs your yes.** Where Godot has a style, we use that one.
- **You judge sounds.** The AI only checks volume, length and loops.
- **Bad news first.** Red and untested things stand at the top.
- **Source and license** are noted for every image, model and sound from outside.

---

### 3.2. Phase 1: feature planning

> **Runs:** once per feature · **Leads:** AI, you decide · **Ends with:** APPROVE FEATURE

**What do we want, and how will it look and feel?**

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

| Step | Lives in | Who | What comes out | You |
|---|---|---|---|---|
| FEATURE 📦 | issue | feature director | One goal, and the table of [questions and decisions](#323-questions-and-decisions) | give the goal |
| BRAINSTORM 🧠 | comment 1 | feature planner | Ideas: must, nice, out. Open questions. | can skip it |
| RESEARCH ✒️ | comment 2 | feature planner | What already exists | can skip it |
| REQUIREMENTS ✅ | comment 3 | feature planner | Numbered sentences, each with its proof | **read it** |
| CONCEPT 💡 | comment 4 | feature planner | How it works, its data, new folders and classes, platforms it cannot run on | can skip it |
| MOCKUP 📐 | issue | UI/UX designer | A picture of every screen in every state | **look at it** |
| DOCS 📚 | issue | feature planner | Class pages and guide, in the wiki | **read it** |
| 🟪 APPROVE FEATURE 📝 | issue | you | Yes, or a list of changes | **decide** |

- **No screen, no MOCKUP.** Then the DOCS follow the CONCEPT.
- **The docs are the contract.** They come before the code, and the code follows them exactly.
- **New folders and classes** stand in the CONCEPT. All other files are named by the tasks.
- **Only you can answer it?** The AI asks at once and recommends something. The rest it decides and writes down.

Your yes freezes the plan. The AI can never give it.

#### 3.2.1. How to read a plan

Three looks are enough, in this order:

| Look at | Ask yourself |
|---|---|
| **1. MOCKUP** | Can I picture it? |
| **2. DOCS** | Do I want to use it like this? |
| **3. REQUIREMENTS** | Is something missing or wrong? |

#### 3.2.2. The four comments

BRAINSTORM, RESEARCH, REQUIREMENTS and CONCEPT stand under the FEATURE. One page tells the whole story.

1. **Created at once**, right after the FEATURE and in this order.
2. **Exactly four.** They are edited, never doubled. GitHub keeps old versions.
3. **Never deleted.**
4. **Easy to find.** Each starts with its name, and the FEATURE links them.

All other comments are for talking.

**No DATAMODEL, CONTRACT or PATHS issue here:** the data stands in the CONCEPT, the names on the class pages, the files in the tasks.

#### 3.2.3. Questions and decisions

**One table in the FEATURE**, for both phases:

| Question | Decision | Decided by |
|---|---|---|
| Can a listener stop an event? | No. Every listener hears it. | me, 2026-12-19 |
| Which name does the helper class get? | `PickerNumberField`, it stays internal. | the AI, 2026-12-19 |

*The rows are examples.*

- **Rows are never deleted.** A changed mind gets a new row that names the old one.
- **No answer yet?** The row says "open", with a recommendation.
- **Answers from a chat or a comment** are copied here at once.
- **All features together:** [Action-Decision-Dashboard](Agentic-AI-Workflow#5-the-action-decision-dashboard)

#### 3.2.4. Why numbered requirements?

`REQ-1`, `REQ-2` and so on. Each can be proven, for example "`from_hours(4)` shows 4 hours in the inspector".

- **Tests take their values from here** and from the docs, never from the code. Otherwise they only prove that the code does what it does.
- **Tasks, review and playtest use the same numbers.** So nothing is forgotten.
- **A wrong value here gets built.** That is why you should read them.

---

### 3.3. Phase 2: autonomous delivery

> **Runs:** once per feature · **Leads:** AI alone · **Ends with:** the report

**Build it, prove it, hand it over.** If the plan has the answer, nobody is asked.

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
| PLAN TASKS | per feature | task planner or feature director | One complete issue per task, at most [600 lines](#23-optimal-pull-request-size-for-humans) |
| BUILD TASK | per task | development director, for ART the art director | Code, unit tests, class reference |
| CHECK TASK | per task | scripts | Compiles, hooks pass, size, files and names match |
| MERGE TASK | per task | script | One squashed pull request |
| TEST RUN | for several features | scripts, QA director | Full build, all unit tests |
| SECOND LOOK | per feature | reviewer | A list of mistakes |
| FIX 🔨 | one round | developer | A BUGFIX task, with a test for each mistake |
| PLAYTEST 🎮 | for several features | scripts, UI/UX designer, playtester when red | Examples in GDScript and C#, screenshots, measurements |
| FINISH 🏁 | per feature | finalizer, reporter | Checked docs, release line, feature in the main branch |

#### 3.3.1. A fresh agent for a fresh task

- A developer reads only its task and the code, not the whole plan.
- It takes the next task only while its memory is small. Then [a fresh one](#24-what-makes-an-ai-expensive) takes over.
- Several features can run at the same time, each on its own branch.

#### 3.3.2. What is in a task?

| Part | For | Content |
|---|---|---|
| **Top** | you | Goal, size, what works afterwards |
| **Details**, folded in | the agent | Requirements with values, signatures, every file it changes, tests, what must be built before |

The details are complete. The agent never needs the plan.

**All files at a glance:** a script collects the files of all tasks into one folded list in the FEATURE. The development director uses it too: only tasks with different files run in parallel.

#### 3.3.3. Why a second look?

Everyone overlooks their own mistakes, an AI too. So another agent reads the whole feature once.

For `TimeSpan` ([#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966)) it found three serious mistakes, although every task had been checked. The fix: [#2398](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2398)

#### 3.3.4. One build for several features

A full build takes long and needs the whole computer. So about five features share one.

- **First build:** compile and run the unit tests.
- **Second build**, after review and fixes: all unit tests again, then the playtests.
- **Features of one theme go together**, for example `TimeSpan`, `DateTime`, `Stopwatch`. The themes: [planned version](Planned-Version-0.4.0#features)
- **Red?** That feature gets a BUGFIX. The others go on.
- **Only green features reach the main branch.** Tests are never loosened.

---

## 4. What the AI may decide

| Situation | The AI |
|---|---|
| The plan has the answer | builds it like that |
| Files and tasks | decides |
| A small gap nobody sees from outside | decides and writes it down |
| A gap in the public API, look or behavior | asks you, and works on something else |
| The plan contradicts itself | asks you |
| The same thing fails twice | stops this feature and reports |

**You are away?** Open questions wait in the table with a recommendation. The work goes on elsewhere.

It never does these things alone:

- approve a feature
- publish a release
- change the frozen plan
- loosen or remove a test
- delete anything for good, such as a branch or one of the four comments

What it decided without you stands on the [Action-Decision-Dashboard](Agentic-AI-Workflow#5-the-action-decision-dashboard) and in the issue.

---

## 5. The report

One page per feature, readable in two minutes:

1. **Red, open or not tested**, with the reason
2. **Screenshots** next to the MOCKUP
3. **What the AI decided alone**
4. **Measurements:** expected and measured
5. **Pull requests** with their sizes

---

## 6. Reviewing afterwards

You can check everything whenever you like.

| You want to know | Look at |
|---|---|
| What is finished? | Report |
| What did the AI decide alone? | Dashboard |
| How was a part built? | Pull request of the task |
| Does it look like the MOCKUP? | Screenshots in the PLAYTEST issue |
| Is it fast enough? | Measurements in the report |

**Something is wrong?** Comment on the pull request or the issue. The AI reads new comments at the start of every session and before every common build. It answers each one.

| What it is | What happens |
|---|---|
| A bug, or not as planned | The feature opens again and gets a BUGFIX. |
| A new wish | The feature gets a new task. |
| The plan was wrong | The plan is changed first, and you approve it again. |
| You do not want it any more | `git revert -m 1 <merge commit>` takes the feature back. |

---

**See also:** [Agentic Workflows](Agentic-Workflows) · [Develop a feature from A to Z](How-To-Develop-A-Feature) · [Issue Symbols](Issue-Symbols)
