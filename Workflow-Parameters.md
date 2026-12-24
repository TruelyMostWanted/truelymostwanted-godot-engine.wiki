# Workflow: Parameters and Limits

<!-- no version box -->
Where our workflow is controlled: one file with every setting and every limit. Copy the idea when you build a workflow of your own.

**Just want the file?** [The complete file](#7-the-complete-file) stands at the end of this page, ready to copy.

<!-- toc: numbered -->

<!-- toc -->
**Contents**

1\. [The control point](#1-the-control-point)<br>
&emsp;1.1\. [Who reads it, and when](#11-who-reads-it-and-when)<br>
&emsp;1.2\. [What overrides the file](#12-what-overrides-the-file)<br>
&emsp;1.3\. [How a line looks](#13-how-a-line-looks)<br>
2\. [The limits](#2-the-limits)<br>
&emsp;2.1\. [Agents](#21-agents)<br>
&emsp;2.2\. [Claude limits](#22-claude-limits)<br>
&emsp;2.3\. [Hardware](#23-hardware)<br>
&emsp;2.4\. [Workspace](#24-workspace)<br>
&emsp;2.5\. [Background tasks](#25-background-tasks)<br>
3\. [All other parameters](#3-all-other-parameters)<br>
&emsp;3.1\. [Project](#31-project)<br>
&emsp;3.2\. [Folders](#32-folders)<br>
&emsp;3.3\. [Repository](#33-repository)<br>
&emsp;3.4\. [Pipeline](#34-pipeline)<br>
&emsp;3.5\. [Commands](#35-commands)<br>
&emsp;3.6\. [Orca IDE](#36-orca-ide)<br>
4\. [What happens at a limit](#4-what-happens-at-a-limit)<br>
5\. [Build your own](#5-build-your-own)<br>
6\. [Not active or not tested yet](#6-not-active-or-not-tested-yet)<br>
7\. [The complete file](#7-the-complete-file)
<!-- /toc -->

## 1. The control point

**One file controls everything: `.agents/project.ini` in the repository.** It says how many [agents](Workflow-Terms) may work, how busy the computer may get, and how the project is built. Whoever wants to change the workflow looks here first.

```mermaid
%%{init: {"themeVariables": {"fontSize": "12px"}, "flowchart": {"nodeSpacing": 20, "rankSpacing": 34, "padding": 6, "wrappingWidth": 220}}}%%
flowchart LR
    Y["You<br>edit one line"] --> F["project.ini<br>all settings and limits"]
    F --> R["One reader<br>units, defaults, typing mistakes"]
    R --> C["Counting script<br>How many agents may start?"]
    R --> G["Load guard<br>Is the computer too busy?"]
    R --> S["Work scripts<br>build, test, merge, release"]
    C --> O["Orchestrator<br>starts the agents"]
    G --> O
    classDef person fill:#8250df,stroke:#4c2889,color:#ffffff
    classDef plan fill:#1f6feb,stroke:#0b3d91,color:#ffffff
    classDef build fill:#1a7f37,stroke:#0b4a1e,color:#ffffff
    classDef top fill:#57606a,stroke:#32383f,color:#ffffff
    class Y person
    class F,R plan
    class C,G,S build
    class O top
```

*The orchestrator is the main AI session. It starts all other agents: [The Team](Workflow-Team).*

### 1.1. Who reads it, and when

| Who | When | An edit counts |
|---|---|---|
| **Scripts** that build, test, merge or create a working copy | at every start | from the next start on. A running build keeps its number of compilers. |
| **Counting script** | before new agents start | at once |
| **[Load guard](Workflow-Load-Guard)** | every 30 seconds | from the next measurement on |
| **Orchestrator** | at the start of a session, and whenever it asks a script | for limits at once, for things like the language at the next look |

- **All of them use the same reader**, with one table of names, units and defaults.
- **Working copies share one file.** An agent in its own git worktree reads the file of the main folder, not an old copy.

---

### 1.2. What overrides the file

The upper row wins:

| Where | Example | Counts for |
|---|---|---|
| A line in the FEATURE issue | `- Workflow: HumanInTheLoop`, `- Tasks as: Commits` | this feature. Works only for the workflow and for [tasks as branches or commits](Workflow-Task-Commits). |
| An option of the counting script | `--max-agents-parallel 4` | this one call |
| `project.ini` | `MAX_AGENTS_PARALLEL = 20` | the project |
| Default | `15` | every project that leaves the line empty |

**Start arguments are a shortcut, not a second place.** `MaxCpuUsage=60%` in the start line of a session is written into the file. It still counts tomorrow.

---

### 1.3. How a line looks

```ini
[HARDWARE_LIMITS]
MAX_CPU_USAGE = 60%     ; everything after the semicolon is a comment
```

- **Units:** `60%` is a share, `20GB` a size, `8` a number.
- **`off`** switches a limit off. **Empty** means the default.
- **Sections** are for people. The scripts look only at the names, so every name exists once.
- **A typing mistake stops nobody.** The line is reported with its number, and the default counts. For an unknown name the check suggests the closest one.

---

## 2. The limits

*Default: what counts when the line is empty. Example: the limits chosen for this engine.*

### 2.1. Agents

`[AGENTS]`: how many work at the same time.

| Parameter | Unit | Default | Example | Meaning |
|---|---|---|---|---|
| `MAX_AGENTS_PARALLEL` | number | `15` | `20` | Agents that run at the same time. Agents started by agents count too, and so do agents that wait at the [gate](Workflow-Load-Guard#3-how-an-agent-sleeps). |
| `MAX_FEATURES_PARALLEL` | number | `10` | `10` | Features the agents work on at the same time. At the limit, new agents may only join a feature that is already in work. |
| `MODELS` | text | `Fable,Opus,Sonnet,Haiku` | `Opus,Sonnet` | AI models an agent may run on. The orchestrator picks one of them for each job. |

### 2.2. Claude limits

`[CLAUDE_LIMITS]`: the allowance of the AI subscription.

| Parameter | Unit | Default | Example | Meaning |
|---|---|---|---|---|
| `MAX_CONTEXT_LIMIT` | % | (empty) | `60%` | How full the memory (context) of the orchestrator may get before a fresh session takes over. Empty: 40 %, on the model Fable 60 %. |
| `MAX_5HOUR_LIMIT` | % | `80%` | `90%` | Used part of the 5-hour allowance of the subscription. From here on no new agent starts. |
| `MAX_7DAY_LIMIT` | % | `90%` | `100%` | The same for the weekly allowance. |

If the used part is unknown or older than 15 minutes, at most 2 agents may run.

### 2.3. Hardware

`[HARDWARE_LIMITS]`: how busy the computer may get.

| Parameter | Unit | Default | Example | Meaning |
|---|---|---|---|---|
| `HARDWARE_LIMITS_INCLUDE_OTHER_PROCESSES` | `true` or `false` | `false` | `true` | `true`: `MAX_CPU_USAGE`, `MAX_RAM_USAGE` and `MAX_GPU_USAGE` count the whole computer, your own programs included. `false`: only what the agents started. |
| `MAX_CPU_USAGE` | % | `75%` | `60%` | Processor load. |
| `MAX_CPU_CORES` | % | `60%` | `75%` | Share of the processor cores one build may use. The scripts never take more than `MAX_CPU_USAGE` minus 15 points, so that a build leaves room for the agents. In the example that makes 45 %. |
| `MAX_RAM_USAGE` | % | `75%` | `60%` | Memory. |
| `MAX_GPU_USAGE` | % | `75%` | `60%` | Graphics card: load or memory, whichever is higher. |
| `MAX_TOTAL_USAGE` | % | `75%` | `75%` | Safety net: processor, memory and graphics card of the **whole** computer, your own programs included. |
| `MAX_TOTAL_GPU_USAGE` | % | (empty) | `off` | The same net for the graphics card alone. Empty: like `MAX_TOTAL_USAGE`. `off`: a game you play never stops the agents. |
| `MAX_DISK_USAGE` | % | `70%` | `70%` | How busy the disk of `WORK_DIR` and the project is, whoever keeps it busy. Over 70 % for three measurements: builds, tests and working copies wait. Under 60 % for three: they go on. |

**Two kinds of load.** `HARDWARE_LIMITS_INCLUDE_OTHER_PROCESSES` decides what `MAX_CPU_USAGE`, `MAX_RAM_USAGE` and `MAX_GPU_USAGE` count. With `false` it is only what the agents started, your game and your browser do not count. With `true` it is the whole computer. The two `TOTAL` limits always look at the whole computer: if your game needs the power, the agents give way.

**The disk** always counts as a whole, like the `TOTAL` limits: for every file an agent writes, the virus scanner works too, under its own name. Measured is the share of time in which the disk had something to do. That says nothing about free space, which is `MIN_DISK_SPACE_LEFT`.

### 2.4. Workspace

`[WORKSPACE_LIMITS]`: working copies and disk space.

| Parameter | Unit | Default | Example | Meaning |
|---|---|---|---|---|
| `MAX_WORKTREES_PARALLEL` | number | (empty) | `15` | Working copies (git worktrees) beside the main folder. Empty: no limit. |
| `MIN_DISK_SPACE_LEFT` | GB | `20GB` | `20GB` | Free space on the drive of `WORK_DIR`. A lower limit: it counts when **less** is free. |

### 2.5. Background tasks

`[BACKGROUND_TASKS]`: running programs. Only what the agents started counts.

| Parameter | Unit | Default | Example | Meaning |
|---|---|---|---|---|
| `MAX_BACKGROUND_TASKS` | number | `30` | `30` | Agents plus the background commands they and the orchestrator started. |
| `MAX_BACKGROUND_COMMANDS_PER_AGENT` | number | `1` | `1` | Background commands of one agent. |
| `MAX_GIT_PROCESSES_PARALLEL` | number | `50` | `50` | Running git programs. Idle git helpers that only watch files do not count. |
| `MAX_BASH_PROCESSES_PARALLEL` | number | `100` | `60` | Running shells. Expect 3 to 4 per working agent. |
| `MAX_BUILDS_PARALLEL` | number | `1` | `1` | Builds on this computer at the same time. |
| `MAX_PLAYTESTS` | number | `2` | `2` | Games or editors the agents opened with a window. |

---

## 3. All other parameters

*Default: what stands in a new project file. (empty): fill it in when you need it.*

### 3.1. Project

| Parameter | Unit | Default | Example | Meaning |
|---|---|---|---|---|
| `PROFILE` | `engine` or `game` | (empty) | `engine` | `engine`: a fork of Godot. `game`: a Godot project. |
| `WORKFLOW` | `HumanInTheLoop` or `FullAgentic` | `HumanInTheLoop` | `FullAgentic` | [Which of the two workflows](Agentic-Workflows) counts. One FEATURE may differ. |
| `AUTO_APPROVE_MERGES` | `true` or `false` | `true` | `false` | Who merges a finished feature: [both values](Full-Agentic-Development#334-optional-you-approve-every-merge). |
| `FEATURE_BATCH_SIZE` | number | `5` | `8` | Features that share [one build](Full-Agentic-Development#333-one-build-for-several-features). |
| `FEATURE_TASKS_AS` | `Branches` or `Commits` | `Branches` | `Commits` | How a task reaches the feature branch: [as a branch or as a commit](Workflow-Task-Commits). One FEATURE may differ. |
| `CHAT_LANGUAGE` | text | `en` | `en` | Language of the chat with you. |
| `ISSUE_LANGUAGE` | text | `en` | `en` | Language of issues, pull requests and wiki. |
| `PERSON_ACCOUNTS` | text | (empty) | `my-account` | Your accounts on the platform, separated by spaces. Only their comments are orders. Empty: the owner of `REPO`. |
| `R46_EMERGENCY_HANDOVER` | `on` or `off` | `on` | `off` | `on`: at the weekly limit another AI tool may take over. |
| `TRACKER_ISSUE` | text | (empty) | `1` | Number of the issue that carries work without an issue of its own. |
| `LAST_INTEGRATED_COMMIT` | text | (empty) | (empty) | Written by the scripts after a merge. Leave it empty. |

### 3.2. Folders

All folders are on the computer the agents work on.

| Parameter | Unit | Default | Example | Meaning |
|---|---|---|---|---|
| `LOCAL_PATH` | text | (empty) | `D:/my-engine` | Main folder of the repository. |
| `WORK_DIR` | text | (empty) | `D:/wt` | Folder for working copies, logs and notes. Keep it short, Windows limits the length of paths. |
| `TEST_PROJECT` | text | (empty) | `D:/my-engine-tests` | Folder of the project with the tests and examples. |
| `WIKI_DIR` | text | (empty) | (empty) | Local copy of the wiki. Empty: `wiki-main` in `WORK_DIR`. |
| `WARM_BUILD_DIR` | text | (empty) | (empty) | The one folder for quick builds in between. Empty: `warm/engine` in `WORK_DIR`. |
| `GEN_CHECKOUT` | text | (empty) | (empty) | Folder with the generated headers, for the quick syntax check. Empty: the main folder. |
| `PRIORITY_LIST` | text | (empty) | `D:/wt/order.md` | List of the features in their order. The load guard reads it to see [who matters most](Workflow-Load-Guard#4-who-sleeps-first). |

### 3.3. Repository

| Parameter | Unit | Default | Example | Meaning |
|---|---|---|---|---|
| `PLATFORM` | `github` or `gitlab` | `github` | `github` | `github` or `gitlab`. |
| `HOST` | text | `github.com` | `github.com` | Address of the platform, for an own GitLab server its domain. |
| `OWNER` | text | (empty) | `my-account` | Account or group the repository belongs to. |
| `REPO` | text | (empty) | `my-account/my-engine` | The repository as `owner/name`. |
| `BASE_BRANCH` | text | (empty) | `main` | Finished features are merged into this branch. |
| `PROTECTED_BRANCHES` | text | (empty) | `main releases` | Branches nobody may delete or overwrite, separated by spaces. Empty: `BASE_BRANCH`. |

A project board needs more lines: `PROJECT_...`, `STATUS_...` and `OPT_...` hold the IDs of its fields. A setup script writes them, nobody types them.

### 3.4. Pipeline

Test runs and releases on the platform.

| Parameter | Unit | Default | Example | Meaning |
|---|---|---|---|---|
| `DEV_PIPELINE` | text | (empty) | `dev.yml run_name=<name>` | Workflow file of a test run on the platform, and its inputs. `<name>` becomes the name of the run. |
| `DEV_NAME` | text | (empty) | `MyEngine` | Project in the name of a run, for example `MyEngine1.2.0-Dev3`. Empty: the name of the repository. |
| `DEV_BUILD_DIR` | text | (empty) | (empty) | Folder for downloaded builds, outside the repository. Empty: `dev-builds` in `WORK_DIR`. |
| `DEV_VERSION_COMMAND` | text | (empty) | (empty) | Prints the version a downloaded build shows. The script compares it with the name of the run. |
| `RELEASE_NAME_PATTERN` | text | (empty) | `^v[0-9]+\.[0-9]+\.[0-9]+$` | Pattern a release tag must match. |

### 3.5. Commands

The workflow knows the steps, the project knows the commands. That is why the same workflow fits an engine and a game.

| Parameter | Default | Meaning |
|---|---|---|
| `BUILD_COMMAND` | own script | Builds the project. `<jobs>` becomes the number of compilers `MAX_CPU_CORES` allows. |
| `BUILD_GREP` | `error\|warning C` | Which lines of the build log are worth showing. |
| `BUILD_LOCK` | (empty) | File that says who builds right now. The next one waits. Empty: no lock. |
| `GLUE_COMMAND` | own script | Writes the C# side of the engine API. |
| `ASSEMBLIES_COMMAND` | own script | Builds the C# libraries. |
| `TEST_COMMAND` | own script | Runs the unit tests. |
| `UNIT_COMMAND` | own script | Runs only the unit tests that match `<filter>`. Empty: `TEST_COMMAND` with the filter added. |
| `UNIT_COUNT` | (empty) | Pattern that finds the number of tests that ran. No test ran means red. |
| `DOCTOOL_COMMAND` | own script | Writes the class reference anew. |
| `DOCTOOL_PATHS` | (empty) | Folders that must be unchanged after it. A change means: somebody forgot the docs. |
| `LINT_COMMAND` | own script | Checks the style of the changed files. |
| `CHECKS_COMMAND` | (empty) | Runs the checks of one feature in the test project. |
| `BATCH_CHECKS_COMMAND` | (empty) | The same for a build of several features. |
| `PLAYTEST_COMMAND` | own script | Runs the playtest. The playtest refuses to start without it. |
| `PLAYTEST_CHECK_COMMAND` | (empty) | A quick check of the scripts before the playtest. |
| `PLAYTEST_REQUIRES` | (empty) | File that must exist before a playtest starts, for example the finished build. |
| `BENCH_COMMAND` | (empty) | Runs the speed measurement. The measurement refuses to start without it. |
| `TESTPROJECT_NEW_COMMAND` | (empty) | Creates the folder of a new feature in the test project. |
| `TEST_GUARD_PATHS` | (empty) | Pattern: which files count as tests. A changed old test stops the merge. Empty: the usual folder and file names. |
| `PROCESS_PATTERN` | `godot*\|scons*` | Programs the orchestrator watches for hanging ones. |

- **Own script:** our workflow brings a script for the step. Put your own command there instead.
- **Empty** usually means: this step is skipped.
- **Placeholders** the scripts fill in: `<worktree>`, `<testproject>`, `<feature>`, `<branch>`, `<filter>`, `<issue>`, `<jobs>`.
- An example for each command stands in [the complete file](#7-the-complete-file).

### 3.6. Orca IDE

Orca is a program that shows many AI sessions and working copies side by side. With `ORCA_IDE = on` you see on the left what every agent is doing, without reading the chat. Orca is only a window: when it is closed or not installed, the work goes on as before.

| Parameter | Unit | Default | Example | Meaning |
|---|---|---|---|---|
| `ORCA_IDE` | `on` or `off` | `off` | `on` | `on`: the workflow uses the Orca IDE, and a new session opens there as a tab instead of a terminal window. `off`: the two settings below do nothing. |
| `SHOW_WORKTREES` | `on` or `off` | `on` | `on` | Every working copy (git worktree) shows its issue, its title and a short status in the list of Orca. |
| `FEATURE_TABS` | number | `0` | `2` | So many features run as a Claude session of their own, each in its own tab. The others stay agents of the main session. `0`: none. |

**The status behind a working copy** is set by the scripts at the start and at the end of an agent:

| You read | It means |
|---|---|
| `builds: developer` | This agent works on it now. |
| `waits for an agent` | Nobody works on it. |
| `waits for build` | The feature is written and waits for the next common build. |
| `needs you: <question>` | A question or a blocker. |
| `finished` | The task is done, or its issue is closed. |

A name or a comment you wrote yourself is never replaced.

**A feature in its own tab** is a session you can open and read while it works. It counts in `MAX_AGENTS_PARALLEL` and `MAX_FEATURES_PARALLEL` like every other agent.

---

## 4. What happens at a limit

No limit stops the work with an error. First nothing new starts, then the least important work waits.

| Limit reached | What happens | Who does it |
|---|---|---|
| `MAX_AGENTS_PARALLEL`, `MAX_BACKGROUND_TASKS` | No new agent until one is finished. | counting script |
| `MAX_FEATURES_PARALLEL` | No new feature. Agents for running features may start. | counting script |
| `MAX_CONTEXT_LIMIT` | The orchestrator hands over to a fresh session. | orchestrator |
| `MAX_5HOUR_LIMIT` | No new agent. At 5 points more, and at least 90 %, the running ones save their work and report. | counting script, orchestrator |
| `MAX_7DAY_LIMIT` | No new agent until the week is over. | counting script |
| CPU, RAM, GPU, git and shells | No new agent. Builds and tests wait, then [agents sleep](Workflow-Load-Guard), the least important first. | load guard |
| Compilers, builds, playtests | No new agent, builds and tests wait. Nobody sleeps, that would not help. | load guard |
| `MAX_DISK_USAGE` | Builds, tests, new agents and working copies that come or go wait. Nobody sleeps, that would not help. A short peak does nothing. | load guard |
| `MAX_WORKTREES_PARALLEL` | No new working copy and no new feature. Existing ones stay. | script for working copies |
| `MIN_DISK_SPACE_LEFT` | No new working copy, no build, no new agent. An agent looks for what can be cleaned up. | script, load guard |
| `MAX_BACKGROUND_COMMANDS_PER_AGENT` | The second command is refused, with a sentence that says what to do. | gate of the load guard |

**One more brake without a parameter:** the counting script wants 6 GB of free memory for every new agent and leaves 8 GB alone.

**Some parameters are only instructions.** `MODELS`, `FEATURE_BATCH_SIZE`, the chat language and the emergency handover are followed by the orchestrator. No script refuses anything if it forgets them. The counting script also only gives an answer, the orchestrator has to ask.

---

## 5. Build your own

You do not need our scripts. Start with the first three parts, the rest can come later:

| | Part | Job |
|---|---|---|
| 1 | **One file** with all limits, in the repository | People see and change everything in one place. |
| 2 | **One reader** that every script uses | Knows names, units and defaults. Reports typing mistakes. |
| 3 | **One counting script** with a one-line answer, for example `ALLOW 3` | The orchestrator calls it before it starts agents. It does not count by itself. |
| 4 | **One load guard**, a loop without AI | Measures and decides who waits. |
| 5 | **One gate** before every command of an agent | Makes the waiting real. In Claude Code this is a `PreToolUse` hook. |

**Ideas worth copying**

- **Read the file every time.** Then nobody has to restart anything after an edit.
- **No second default.** A number that also stands in a script or an instruction text will be wrong one day.
- **Name the limit in every refusal.** `50 git > 40` helps, "too busy" does not.
- **Let scripts measure.** An AI that watches the load costs tokens every minute.
- **A mistake in the file must not stop running agents.** Report it and go on with the default.
- **Waiting is better than stopping.** Nothing an agent has learned gets lost.
- **Count only what you started**, and end only what you can prove is yours.

**A start in Python.** It covers parts 2 and 3 for four of the limits. Run it in the repository with the number of running agents:

```python
import configparser, os, shutil, sys

DEFAULTS = {"MAX_AGENTS_PARALLEL": "15", "MAX_CPU_USAGE": "75%", "MAX_CPU_CORES": "60%", "MIN_DISK_SPACE_LEFT": "20GB"}


def limits(path=".agents/project.ini"):
    """Every value, read anew. An empty line means the default, off means no limit."""
    ini = configparser.ConfigParser(inline_comment_prefixes=(";",), interpolation=None, strict=False)
    ini.optionxform = str
    ini.read(path, encoding="utf-8")
    found = dict(DEFAULTS)
    for section in ini.sections():
        found.update({name: value for name, value in ini[section].items() if value})
    return found


def number(name, values):
    """60% -> 60, 20GB -> 20, off -> None. A typing mistake is reported and the default holds."""
    for text in (values[name], DEFAULTS[name]):
        if text.lower() == "off":
            return None
        try:
            return float(text.upper().removesuffix("%").removesuffix("GB"))
        except ValueError:
            print(f"{name} = {text}: not understood, the default holds", file=sys.stderr)


if __name__ == "__main__":
    values, running = limits(), int(sys.argv[1])  # how many agents run now
    most, disk = number("MAX_AGENTS_PARALLEL", values), number("MIN_DISK_SPACE_LEFT", values)
    free = shutil.disk_usage(".").free / 2**30
    allow = 99 if most is None else max(0, int(most) - running)
    if disk is not None and free < disk:
        allow = 0
    share = number("MAX_CPU_CORES", values) or 100
    print(f"ALLOW {allow}  jobs={max(1, int(os.cpu_count() * share / 100))}  disk={free:.0f}GB")
```

---

## 6. Not active or not tested yet

As of 2026-12-23. The scripts exist, but not everything has proven itself.

| What | State |
|---|---|
| `project.ini` in this engine | Not switched on yet. The settings still stand in the older `.agents/project.md`. The reader understands both, `project.ini` wins. |
| One default in one place | Not fully reached. A few older scripts still carry a copy of a default, for example for the Claude limits, and one watch script has fixed warning values. |
| Load guard | Tested with made-up measurements. On the real computer it only ran for 30 seconds and changed nothing. |
| The gate (hook) that makes agents sleep | Not switched on yet. Tried with one small separate session: its agent waited 39 seconds and then went on. Without the gate the guard only reports, and the orchestrator has to act. |
| A long sleep of up to 55 minutes | Not tested. |
| Stopping an agent and continuing it later, the way without the gate | Not tested. |
| `MAX_GPU_USAGE` with a real game started by agents | Not tested, only 0 % was ever measured. |
| A real feature in its own tab (`FEATURE_TABS`) | Tried only with a small test session: start, message to the main session, answer and closing worked. |
| Orca on Linux and macOS | Not tested. |
| `MAX_DISK_USAGE` on Linux | Written, but only tried on Windows. On macOS, on a network drive and in a container the disk is not measured, and the limit does nothing. |
| Linux and macOS | Not tested. The load of the graphics card per program is not measured there at all. |

---

## 7. The complete file

All sections and all parameters, ready to copy to `.agents/project.ini`. The limits are the ones chosen for this engine. Names, folders and commands are examples for a fork of Godot on Windows: change them.

```ini
; All parameters of this project. Edit freely: the scripts and the load guard read it anew every time.
; NAME = value ; comment.   60% = share, 20GB = size, off = no limit, empty = the default in the comment.

[AGENTS]
; How many agents work at the same time
MAX_AGENTS_PARALLEL = 20                             ; running agents, agents of agents included (default 15)
MAX_FEATURES_PARALLEL = 10                           ; features the agents work on at the same time (default 10)
MODELS = Opus,Sonnet                                 ; models an agent may run on (default Fable,Opus,Sonnet,Haiku)

[CLAUDE_LIMITS]
; Limits of the Claude subscription
MAX_CONTEXT_LIMIT = 60%                              ; context of the main session that starts the handover (empty: 40 %, Fable 60 %)
MAX_5HOUR_LIMIT = 90%                                ; 5 hour usage from which no agent starts (default 80%)
MAX_7DAY_LIMIT = 100%                                ; weekly usage from which no agent starts (default 90%)

[HARDWARE_LIMITS]
; Load of the machine
HARDWARE_LIMITS_INCLUDE_OTHER_PROCESSES = true       ; true: MAX_CPU_USAGE, MAX_RAM_USAGE and MAX_GPU_USAGE count the whole machine, your own programs included; false: only what Claude started (default false)
MAX_CPU_USAGE = 60%                                  ; CPU, sum of all processes started by Claude (default 75%)
MAX_CPU_CORES = 75%                                  ; share of the cores one build or compiler run may use (scons -j); at most MAX_CPU_USAGE - 15, room for the agents, and never more than the limits leave when it starts (default 60%)
MAX_RAM_USAGE = 60%                                  ; RAM, sum of all processes started by Claude (default 75%)
MAX_GPU_USAGE = 60%                                  ; GPU load or memory (the higher one), sum of all processes started by Claude (default 75%)
MAX_TOTAL_USAGE = 75%                                ; safety net: CPU, RAM and GPU of the whole machine, your own programs included (default 75%)
MAX_TOTAL_GPU_USAGE = off                            ; the same net for the GPU alone (empty: as MAX_TOTAL_USAGE, off: a game never blocks; when MAX_GPU_USAGE counts the whole machine, that one has to be off too)
MAX_DISK_USAGE = 70%                                 ; busy time of the disk of WORK_DIR and the project, all programs; over it for 90 s: no build, test run, worktree, until it is under 60% (10 points less) or 5 min under the limit (default 70%)

[WORKSPACE_LIMITS]
; Worktrees and disk
MAX_WORKTREES_PARALLEL = 15                          ; git worktrees of the repository beside the main folder (empty: no limit)
MIN_DISK_SPACE_LEFT = 20GB                           ; free space of the drive of WORK_DIR; below it no new worktree and no heavy run (default 20GB)

[BACKGROUND_TASKS]
; Processes; only what Claude started counts, never your own programs
MAX_BACKGROUND_TASKS = 30                            ; agents plus their background commands and monitors, those of the main session included (default 30)
MAX_BACKGROUND_COMMANDS_PER_AGENT = 1                ; background commands and monitors of one agent (default 1)
MAX_GIT_PROCESSES_PARALLEL = 50                      ; git started by Claude, without idle fsmonitor daemons (default 50)
MAX_BASH_PROCESSES_PARALLEL = 60                     ; bash and sh started by Claude, 3 to 4 per working agent (default 100)
MAX_BUILDS_PARALLEL = 1                              ; local builds (scons, msbuild) (default 1)
MAX_PLAYTESTS = 2                                    ; Godot started by Claude with a window (default 2)

[PROJECT]
; The project
PROFILE = engine                                     ; engine: a fork of Godot, game: a Godot project
WORKFLOW = FullAgentic                               ; one FEATURE may differ with the line `- Workflow: FullAgentic`
AUTO_APPROVE_MERGES = false                          ; FullAgentic: false = a finished feature waits for you before it is merged
FEATURE_BATCH_SIZE = 8                               ; features per common build
FEATURE_TASKS_AS = Commits                           ; Branches: a branch and a pull request per task; Commits: a task is one commit on the feature branch, one pull request per feature; one FEATURE may differ with the line `- Tasks as: Commits`, a feature that was begun keeps its way
CHAT_LANGUAGE = en                                   ; language of the chat
ISSUE_LANGUAGE = en                                  ; language of issues, pull requests and wiki
PERSON_ACCOUNTS = my-account                         ; your accounts on the platform (empty: the owner of REPO)
R46_EMERGENCY_HANDOVER = off                         ; off: no handover to another tool at the weekly limit
TRACKER_ISSUE = 1                                    ; issue that carries work without an own issue
LAST_INTEGRATED_COMMIT =                             ; written by the scripts after a merge

[ORCA]
; The Orca IDE: what you see there while the agents work
ORCA_IDE = on                                        ; on: the workflow uses the Orca IDE, a new session opens there as a tab; off: the two lines below do nothing
SHOW_WORKTREES = on                                  ; every worktree shows its issue and a short status in the list of Orca
FEATURE_TABS = 2                                     ; features that run as an own session in an own tab, the others stay agents of the main session (0 = off)

[FOLDERS]
; Folders on this machine
LOCAL_PATH = D:/my-engine                            ; main folder of the repository
WORK_DIR = D:/wt                                     ; short path for worktrees, logs and notes
TEST_PROJECT = D:/my-engine-tests                    ; folder of the test project
WIKI_DIR =                                           ; clone of the wiki (empty: <WORK_DIR>/wiki-main)
WARM_BUILD_DIR =                                     ; the one warm build folder (empty: <WORK_DIR>/warm/engine)
GEN_CHECKOUT =                                       ; folder with generated headers for the syntax check (empty: the main folder)
PRIORITY_LIST = D:/wt/order.md                       ; list of the features in their order (empty: <WORK_DIR>/issues/next-features/list.md)

[REPOSITORY]
; Platform, repository, board (the IDs are written by the setup script)
PLATFORM = github                                    ; github or gitlab
HOST = github.com                                    ; address of the platform
OWNER = my-account                                   ; account or group of the repository
REPO = my-account/my-engine                          ; owner/name
BASE_BRANCH = main                                   ; finished features are merged into it
PROTECTED_BRANCHES = main releases                   ; no force push, no deletion (empty: BASE_BRANCH)

[PIPELINE]
; Development runs and releases
DEV_PIPELINE = dev.yml run_name=<name>               ; workflow file and inputs of a development run, <name> = its name
DEV_NAME = MyEngine                                  ; project in the name of a run
DEV_BUILD_DIR =                                      ; downloaded builds (empty: <WORK_DIR>/dev-builds)
DEV_VERSION_COMMAND =                                ; prints the version a downloaded build shows
RELEASE_NAME_PATTERN = ^v[0-9]+\.[0-9]+\.[0-9]+$     ; pattern of the release tags

[COMMANDS]
; Commands of the scripts; empty = the step is skipped
; builds the project; <jobs> = compilers MAX_CPU_CORES allows
BUILD_COMMAND = scons platform=windows target=editor dev_build=yes module_mono_enabled=yes tests=yes -j<jobs>
BUILD_GREP = error|warning C                         ; lines of the build log worth showing
BUILD_LOCK = D:/wt/build.lock                        ; lock file: one build at a time
; writes the C# side of the engine API
GLUE_COMMAND = bin/godot.windows.editor.dev.x86_64.mono.console.exe --headless --generate-mono-glue modules/mono/glue
; builds the C# libraries
ASSEMBLIES_COMMAND = python modules/mono/build_scripts/build_assemblies.py --godot-output-dir bin
; all unit tests
TEST_COMMAND = bin/godot.windows.editor.dev.x86_64.mono.console.exe --headless --test
; only the tests of <filter>
UNIT_COMMAND = bin/godot.windows.editor.dev.x86_64.mono.console.exe --headless --test --test-case="<filter>"
UNIT_COUNT =                                         ; pattern of the number of tests that ran
; writes the class reference anew
DOCTOOL_COMMAND = bin/godot.windows.editor.dev.x86_64.mono.console.exe --headless --doctool
DOCTOOL_PATHS = doc/classes modules                  ; must be unchanged after it
; style of the changed files
LINT_COMMAND = pre-commit run --from-ref origin/main --to-ref HEAD
; checks of the test project for one feature
CHECKS_COMMAND = python <testproject>/run_checks.py <feature>
; the same for a common build
BATCH_CHECKS_COMMAND = python <testproject>/run_checks.py --all
; the playtest
PLAYTEST_COMMAND = bin/godot.windows.editor.dev.x86_64.mono.console.exe --path <testproject>
PLAYTEST_CHECK_COMMAND =                             ; quick check of the scripts before the playtest
; path that must exist before a playtest
PLAYTEST_REQUIRES = <worktree>/bin/godot.windows.editor.dev.x86_64.mono.console.exe
BENCH_COMMAND =                                      ; the speed measurement
TESTPROJECT_NEW_COMMAND =                            ; creates the folder of a new feature in the test project
TEST_GUARD_PATHS = (^|/)tests?/                      ; what counts as a test file (pattern)
PROCESS_PATTERN = godot*|scons*                      ; processes the watch looks at
```

---

**Part of:** [Agentic Workflows](Agentic-Workflows) · used by [Human in the Loop](Human-In-The-Loop) and [Full Agentic](Full-Agentic-Development)
