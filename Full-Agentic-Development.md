# Agentic AI Workflow: Full Agentic Development

> [!NOTE]
> Every new feature of this engine is built this way.

**Abstract.** You decide **what** is built, the AI does the rest. It plans a feature on paper, with pictures and docs. You approve the plan. Then the AI builds, tests and merges alone. All work stays in small issues and pull requests, so you can check it at any time.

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
&emsp;&emsp;3.1.1\. [Roles](#311-roles)<br>
&emsp;3.2\. [Phase 1: feature planning](#32-phase-1-feature-planning)<br>
&emsp;&emsp;3.2.1\. [The five comments](#321-the-five-comments)<br>
&emsp;3.3\. [Phase 2: autonomous delivery](#33-phase-2-autonomous-delivery)<br>
&emsp;&emsp;3.3.1\. [What is in a task?](#331-what-is-in-a-task)<br>
&emsp;&emsp;3.3.2\. [Why a second look?](#332-why-a-second-look)<br>
&emsp;&emsp;3.3.3\. [One build for several features](#333-one-build-for-several-features)<br>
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
    P1["1 · Feature planning<br>AI plans, pictures and docs"] --> G["🟪 APPROVE FEATURE<br>the only gate"]
    G --> P2["2 · Autonomous delivery<br>AI alone"]
    P2 --> R["Report to you"]
    R -.->|"a complaint"| P2
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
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

Four directors lead the work: planning, development, art and quality. The orchestrator keeps the overview, and nobody checks their own work.

All agents and their jobs: [The Team](Workflow-Team)

---

### 3.2. Phase 1: feature planning

> **Runs:** once per feature · **Leads:** AI, you decide · **Ends with:** APPROVE FEATURE

**What do we want, and how will it look and feel?**

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    F["FEATURE 📦<br>What do we want?"] --> B["BRAINSTORM 🧠<br>What comes to mind?"]
    subgraph CO["Comments under the FEATURE"]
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
| FEATURE 📦 | issue | feature director | One goal in plain words | give the goal |
| DECISIONS ⚖️ | comment 1 | feature director | Every question and its answer: [Questions and decisions](Workflow-Questions-and-Decisions) | look things up |
| BRAINSTORM 🧠 | comment 2 | feature planner | Ideas: must, nice, out. Open questions. | can skip it |
| RESEARCH ✒️ | comment 3 | feature planner | What already exists | can skip it |
| REQUIREMENTS ✅ | comment 4 | feature planner | Numbered sentences, each with its proof | **read it** |
| CONCEPT 💡 | comment 5 | feature planner | How it works, its data, new folders and classes, platforms it cannot run on | can skip it |
| MOCKUP 📐 | issue | UI/UX designer | A picture of every screen in every state | **look at it** |
| DOCS 📚 | issue | feature planner | Class pages and guide, in the wiki. The guide explains similar names first (`Terms`). | **read it** |
| 🟪 APPROVE FEATURE 📝 | issue | you | Yes, or a list of changes | **decide** |

- **Every issue type has a form:** [Issue symbols](Issue-Symbols#in-issue-titles)
- **No screen, no MOCKUP.** Then the DOCS follow the CONCEPT.
- **The docs are the contract.** They come before the code, and the code follows them exactly.
- **New folders and classes** stand in the CONCEPT. All other files are named by the tasks.
- **Only you can answer it?** The AI asks at once and recommends something. The rest it decides and writes down.

Your yes freezes the plan. The AI can never give it.

**Before you say yes:** [Reading a Plan](Workflow-Reading-a-Plan) shows the three things to look at.

#### 3.2.1. The five comments

DECISIONS, BRAINSTORM, RESEARCH, REQUIREMENTS and CONCEPT stand under the FEATURE. One page tells the whole story: the short description says what we want, everything else stands below it.

1. **Created at once**, right after the FEATURE and in this order.
2. **Exactly five.** They are edited, never doubled. GitHub keeps old versions.
3. **Never deleted.**
4. **Easy to find.** Each starts with its name, and the FEATURE links them.

**Older features** have four of them, starting with BRAINSTORM. Their table of decisions is a later comment, linked at the top of the FEATURE.

All other comments are for talking.

**No DATAMODEL or CONTRACT issue here:** the data stands in the CONCEPT, the names on the class pages, the files in the tasks.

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
    M -->|"no task left"| T["TEST RUN<br>Common build, unit tests of its features"]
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
| PLAN TASKS | per feature | task planner or feature director | One issue per task, [as few tasks as the size allows](Workflow-Pull-Request-Size#4-how-many-tasks-for-a-feature) |
| BUILD TASK | per task | development director, for ART the art director | Code, unit tests, class reference |
| CHECK TASK | per task | scripts | Compiles, hooks pass, size, files and names match |
| MERGE TASK | per task | script | One squashed pull request |
| TEST RUN | per feature after its last task, then together | scripts, QA director | A build and the unit tests of the feature. Then one full build for several features, with their unit tests |
| SECOND LOOK | per feature | reviewer | A list of mistakes |
| FIX 🔨 | one round | developer | A BUGFIX task, with a test for each mistake |
| PLAYTEST 🎮 | for several features | scripts, UI/UX designer, playtester when red | Examples in GDScript and C#, screenshots, measurements |
| FINISH 🏁 | per feature | finalizer, reporter | Checked docs, release line, feature in the main branch |

#### 3.3.1. What is in a task?

A task is short, about half a page. You see at once what is to do. It links the plan and copies nothing.

The first line says where it belongs, for example `CODE 💻 · Child of #40 - Before #43 - After #41`. This task comes after #41 and before #43. A task without a neighbor leaves that part out. Then five parts:

| Part | Content |
|---|---|
| **Problem** | What is missing today, 1 to 3 points |
| **Proposal** | What this task adds, 1 to 3 points |
| **Goal** | What somebody can do afterwards, 1 to 3 points |
| **Docs** | Links to the class page and the guide. They are the contract: whoever builds the task reads them first |
| **Acceptance** | One box for each requirement: what this task does of it, with a link to the requirement |

- **Short:** 300 to 1,000 characters, best about 500. Acceptance, the first line and link addresses do not count. A real one: [#2949](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2949)
- **No files and no lines before it is done.** Afterwards `How it was done` shows the steps you would have done by hand, with links to the files and lines.
- **How many tasks?** The size of the feature decides. A small one is [one single task](Workflow-Pull-Request-Size#4-how-many-tasks-for-a-feature).
- **Four kinds:** CODE 💻, UI/UX 🎨, ART 🧱, FILES 📁. A task with several kinds is named after the one with the most lines. Their forms: [Issue symbols](Issue-Symbols#in-issue-titles)
- **Older tasks** can still have Goal, Steps, Files and Needs.
- **All tasks at a glance:** the list under `## Tasks` of the FEATURE, in working order.
- **At the same time:** only tasks with different files.

#### 3.3.2. Why a second look?

Everyone overlooks their own mistakes, an AI too. So another agent reads the whole feature once.

For `TimeSpan` ([#966](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/966)) it found three serious mistakes, although every task had been checked. The fix: [#2398](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/2398)

#### 3.3.3. One build for several features

Every feature is tested twice: alone, then together with others.

- **Alone:** when its last task is done, the feature is built and runs its own tests. Mistakes show up early.
- **Together:** a full build takes long and needs the whole computer, so eight features share one. It is the final proof.
- **Only the tests of these features run,** not the whole suite. The whole suite runs in the pipeline on GitHub.
- **After review and fixes** the common build runs the same tests again, then the [playtests](How-To-Test-And-Check#step-8-editor-playtest).
- **Features of one theme go together**, for example `TimeSpan`, `DateTime`, `Stopwatch`. The themes: [planned version](Planned-Version-0.4.0#features)
- **Red?** That feature gets a BUGFIX. The others go on.
- **Only [locally green](How-To-Test-And-Check#two-kinds-of-green) features reach the main branch.** A release needs CI green.
- **Tests are never loosened.** A script watches the existing tests, another one compares the built API with the approved class pages: [the checks](How-To-Test-And-Check#checks-that-guard-the-tests-and-the-plan).

#### 3.3.4. Optional: you approve every merge

The parameter `AUTO_APPROVE_MERGES` decides who merges a finished feature into the main branch.

| Value | What happens |
|---|---|
| `true` (default) | The AI merges every locally green feature at once. |
| `false` | The finished feature waits for your yes in the issue 🟪 APPROVE COMPLETION. The AI goes on with the next features and lists what waits. |

- Task merges into the feature branch never wait.
- The merge script checks the parameter itself, so it cannot be forgotten.

---

## 4. What the AI may decide

| Situation | The AI |
|---|---|
| The plan has the answer | builds it like that |
| Files and tasks | decides |
| A small gap nobody sees from outside | decides and writes it down |
| A gap in the public API, look or behavior | asks you, and works on something else |
| The plan contradicts itself | asks you |
| The built API differs from the approved class page | asks you, also when it merges on its own |
| An existing test has to change | writes the reason into the table. A loosened check: asks you |
| The same thing fails twice | stops this feature and reports |

**You are away?** Open questions wait in the table with a recommendation. The work goes on elsewhere.

It never does these things alone:

- approve a feature
- publish a release
- change the frozen plan
- loosen or remove a test
- delete anything for good, such as a feature branch or one of the five comments

What it decided without you stands on the [Action-Decision-Dashboard](Workflow-Questions-and-Decisions#2-the-action-decision-dashboard) and in the issue.

---

## 5. The report

One page per feature, readable in two minutes:

1. **Red, open or not tested**, with the reason
2. **Screenshots** next to the MOCKUP
3. **What the AI decided alone**
4. **Measurements:** expected and measured, with a [tolerance](How-To-Test-And-Check#measurements-and-tolerance) for estimates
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
