# Workflow: The Team

Who does what. The team is the same in both workflows, only the gates are different.

<!-- toc: manual -->
<!-- toc -->
**Contents**

1\. [Roles](#1-roles)<br>
2\. [Directors can do the work too](#2-directors-can-do-the-work-too)<br>
3\. [Alone or in parallel?](#3-alone-or-in-parallel)<br>
4\. [Two limits for directors](#4-two-limits-for-directors)<br>
5\. [Nobody checks their own work](#5-nobody-checks-their-own-work)
<!-- /toc -->


## 1. Roles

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
| Feature planner | FEATURE, its comments, DOCS. | per feature | Fable |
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
| Sprint | Eight features with one common build |
| Sprint review | The report and your comments |

</details>

---

## 2. Directors can do the work too

- **Small job:** the director does it alone. That saves a handover.
- **Big job:** the director starts its agents and puts the results together.

---

## 3. Alone or in parallel?

At the start of a feature the development director looks at the number and sizes of its tasks:

| The feature has | Who builds |
|---|---|
| One small task that does everything, [up to 🔵 S](Workflow-Pull-Request-Size#4-how-many-tasks-for-a-feature) | **Alone:** one developer |
| Only ⚪ XXS, 🟣 XS and 🔵 S tasks, together up to 1500 lines | **Alone:** one developer, one task after another |
| A chain, each task needs the one before | **Alone**, whatever the size |
| Several 🟢 M or 🟡 L tasks that need nothing from each other | **Team:** 2 to 5 developers, one task each |
| One bigger task by itself | **Two developers:** code and unit tests at the same time. The tests follow the docs and the requirements, not the code. |

*The numbers are a first guess. The first features will show better ones.*

- **The choice is written down** with its reason, in the table of the FEATURE. It can change later.
- **Parallel is faster, not cheaper.** Every developer has to read first.
- **Own folder, own branch.** Building in parallel, merging one after another.
- **One task stays one pull request**, even with two developers.
- **The computer sets the limit:** memory, processor and usage.
- **All limits in one place:** [Parameters and Limits](Workflow-Parameters)

---

## 4. Two limits for directors

- The QA director never repairs code. Developers do.
- The review is always done by a fresh reviewer.

---

## 5. Nobody checks their own work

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

**Part of:** [Agentic Workflows](Agentic-Workflows) · used by [Human in the Loop](Human-In-The-Loop) and [Full Agentic](Full-Agentic-Development)
