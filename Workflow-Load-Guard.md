# Workflow: The Load Guard

<!-- no version box -->
Many agents, one computer: a small script lets the least important agents sleep when it gets too busy, and wakes them when there is room.

<!-- toc: numbered -->

<!-- toc -->
**Contents**

1\. [The problem](#1-the-problem)<br>
2\. [How it works](#2-how-it-works)<br>
3\. [How an agent sleeps](#3-how-an-agent-sleeps)<br>
4\. [Who sleeps first?](#4-who-sleeps-first)<br>
5\. [What it never does](#5-what-it-never-does)<br>
6\. [When a script is not enough](#6-when-a-script-is-not-enough)<br>
7\. [What it cannot see](#7-what-it-cannot-see)
<!-- /toc -->

## 1. The problem

One agent needs little. Fifteen agents build, test and search at the same time. Then the computer stutters, and you can no longer work on it.

Stopping agents by hand is no answer. You notice too late, and it is hard to say which agent can wait.

---

## 2. How it works

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 28, "rankSpacing": 28, "padding": 7, "wrappingWidth": 280}}}%%
flowchart TD
    M["MEASURE<br>Every 30 seconds"] --> Q{"Over a limit,<br>three times in a row?"}
    Q -->|"no"| M
    Q -->|"yes"| H["HOLD<br>No new builds, tests or agents"]
    H --> S{"Still over the limit<br>after two more?"}
    S -->|"yes"| A["SLEEP<br>The least important agent waits"]
    A --> S
    S -->|"clearly below, three times"| W["WAKE<br>The most important agent goes on"]
    W -->|"all awake"| M
    classDef check fill:#9a4b00,stroke:#5c2d00,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class M,Q,S check
    class H,A top
    class W build
```

- **The limits** stand in one file: [Parameters and Limits](Workflow-Parameters#2-the-limits). An edit counts from the next measurement on.
- **Measuring costs no tokens.** A script does it, no AI model.
- **One spike decides nothing.** Three measurements in a row do.
- **One after the other.** Between two agents that fall asleep or wake up there are two measurements, so the effect can be seen.
- **Clearly below** means 10 points under a load limit, or 80 % of a number. Otherwise agents would fall asleep and wake up in turns.
- **A busy disk only holds.** Over `MAX_DISK_USAGE` (70 %) three times in a row, builds, tests and working copies that come or go have to wait. Under 60 % three times in a row, they go on. Nobody is put to sleep for it, because thinking agents hardly use the disk.
- **One working copy at a time** is created or removed, even when the disk is free. Each one is made of thousands of files.

---

## 3. How an agent sleeps

An agent works by calling commands. In front of every command stands a gate:

1. The agent wants to run its next command.
2. The gate sees that this agent should sleep, and lets the command wait.
3. There is room again. The command runs as if nothing had happened.

The agent forgets nothing, uses no tokens while it waits, and no running command is cut. After 55 minutes the gate asks it to send the same command again, because a gate in Claude Code may not wait forever.

**Without the gate** the guard can only report. The orchestrator then stops the agent and continues it later. That works too, but it cuts the running command and costs tokens each time.

---

## 4. Who sleeps first?

Every agent has a priority from 0 to 100. The lowest one sleeps first and wakes last.

| Counts | Points | Stays awake longer |
|---|---|---|
| Feature | up to 40 | the one that comes first in the order of the features |
| Kind of work | up to 30 | finishing, then building, then planning |
| Progress | up to 30 | work that started long ago |

The orchestrator can set another priority at any time.

---

## 5. What it never does

- **It ends nothing.** Not an agent, not a build, not one of your programs. It only lets commands wait.
- **It never holds** the orchestrator, an agent that is building with the build lock, an unfinished git operation, or a command that finishes something, such as a commit.
- **It never blocks for good.** Without a sign of life from the guard for 90 seconds, everybody goes on.

**Forgotten programs** of finished agents are reported when at least five of them are older than 30 minutes. Only a program that provably belongs to the agents may then be ended, by its number and never by its name.

---

## 6. When a script is not enough

Some problems need a decision. Then the guard wakes the orchestrator, and it usually sends one small agent to look:

| Report | Meaning |
|---|---|
| `STUCK` | Still too busy, and nobody is left who could sleep. |
| `DISK` | Not enough free space. |
| `LEFTOVERS` | Forgotten programs of finished agents. |
| `LONG SLEEP` | An agent has been asleep for more than 30 minutes. |
| `PARAMETER` | A line in the file cannot be read. |

---

## 7. What it cannot see

- **Work the system does for the agents**, for example the virus scanner. It only counts for the whole computer. That is why the disk is always measured as a whole.
- **Programs that live less than two seconds.**
- **The disk on macOS, on a network drive or in a container.** There the disk limit does nothing.

What is not switched on or not tested yet: [the honest list](Workflow-Parameters#6-not-active-or-not-tested-yet).

---

**Part of:** [Agentic Workflows](Agentic-Workflows) · used by [Human in the Loop](Human-In-The-Loop) and [Full Agentic](Full-Agentic-Development)
