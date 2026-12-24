# Issue symbols

Every issue title starts with a role word and its symbol, then the title: `CODE 💻 Implement the resource class VideoCommand`. The role tells what kind of issue it is. The first line of the issue repeats it as a tag, with a link to its parent. A task also names the task before and after it.

<!-- toc -->
**Contents**

1\. [In issue titles](#in-issue-titles)<br>
2\. [Only in Human in the Loop](#only-in-human-in-the-loop)<br>
3\. [In older issues](#in-older-issues)<br>
4\. [In reports](#in-reports)<br>
5\. [In release posts](#in-release-posts)
<!-- /toc -->

## In issue titles

Every type has a form on GitHub. *File* shows the form, *create* opens a new issue with it.

| Issue type | What it is for | Form | Example |
|---|---|---|---|
| `TRACKER ⏱️` | One version: goal, date and its features in working order | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/tracker.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=tracker.yml) | `TRACKER ⏱️ Track release 0.4.0` |
| `EPIC 🧩` | One big thing, always split into at least two features, no tasks of its own | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/epic.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=epic.yml) | `EPIC 🧩 Support data-driven content from tables to dialogue` |
| `FEATURE 📦` | One goal in plain words, its plan, its decisions and its tasks | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/feature.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=feature.yml) | `FEATURE 📦 Support large data tables in the editor` |
| `MOCKUP 📐` | How it looks: a picture of every screen in every state | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/mockup.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=mockup.yml) | `MOCKUP 📐 Sketch the Data Table dock with row headers` |
| `DOCS 📚` | How you use it: links the class pages and the guide, written before the code | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/docs.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=docs.yml) | `DOCS 📚 Document data tables in the wiki` |
| `APPROVE FEATURE 📝` | 🟪 The gate: a person approves the plan. Done is the yes | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/approve-feature.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=approve-feature.yml) | `APPROVE FEATURE 📝 Approve the plan of TimeSpan` |
| `CODE 💻` | Task: classes with their unit tests | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/code.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=code.yml) | `CODE 💻 Implement the resource class VideoCommand` |
| `UI/UX 🎨` | Task: controls, inspectors, docks, windows, exactly as the MOCKUP | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/ui.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=ui.yml) | `UI/UX 🎨 Implement the control class TimeSpanPicker` |
| `ART 🧱` | Task: images, 3D models, audio | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/asset.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=asset.yml) | `ART 🧱 Create the icons of the PianoRoll control` |
| `FILES 📁` | Task: scenes, resources, test project | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/files.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=files.yml) | `FILES 📁 Create the example scene of the TimeSpanPicker` |
| `BUGFIX 🔨` | Wrong behavior, an error message or a crash | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/bug.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=bug.yml) | `BUGFIX 🔨 Fix duplicate keys not shown in the row header` |
| `PLAYTEST 🎮` | The whole feature is played on the common build | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/playtest.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=playtest.yml) | `PLAYTEST 🎮 Test the whole feature: row headers` |
| `PERFORMANCE ⚡` | A measured requirement is missed: optimize, measure again | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/performance.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=performance.yml) | `PERFORMANCE ⚡ Measure loading a table with 100,000 rows` |
| `FINALIZE 🏁` | Cleanup, docs checked, release line, the report | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/finalize.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=finalize.yml) | `FINALIZE 🏁 Finalize large data tables` |

Every task is a real sub-issue of its feature, and every feature of its tracker. Tasks are done in the order they are listed.

**Comments, not issues.** In [Full Agentic](Full-Agentic-Development#321-the-five-comments), `DECISIONS ⚖️`, `BRAINSTORM 🧠`, `RESEARCH ✒️`, `REQUIREMENTS ✅` and `CONCEPT 💡` are the first five comments of the FEATURE. They have no form.

## Only in Human in the Loop

These issues are created only when a feature runs as [Human in the Loop](Human-In-The-Loop). They have no form on GitHub.

| Issue type | What it is for |
|---|---|
| `BRAINSTORM 🧠` | Ideas, wishes and limits, no decision yet |
| `RESEARCH ✒️` | Does it exist already, which parts help |
| `REQUIREMENTS ✅` | What must be true, numbered, each with its proof |
| `CONCEPT 💡` | How it works |
| `DATAMODEL 🔢` | Data structures with fields, types, bytes and example records |
| `CONTRACT 🤝` | Links one class page per class, with its job and every public name |
| `APPROVE TASKS 📌` | 🟪 Gate: the list of tasks in order |
| `REVIEW CODE 📝` | Mistakes and slow places, once per feature |
| `REVIEW FEATURE 📝` | 🟪 Gate: a person tries the whole feature |
| `APPROVE COMPLETION 📝` | 🟪 Gate: everything is finished, the feature goes into the main branch |

## In older issues

Older issues may still carry `TASK 📌` (now one of the four kinds), `UI 🎨` (now `UI/UX 🎨`), `ASSET 🧱` (now `ART 🧱`), `ITERATE 🔁` (now a new task), `UXREVIEW 👀` (now part of each UI/UX task), `TESTS ✅` (the test plan, now `REQUIREMENTS ✅`), `PATHS 📂` (now the files named in each task), `REVIEW PLAN` (now `APPROVE FEATURE 📝`), `REVIEW TASKS` (now `APPROVE TASKS 📌`), `MILESTONE 🎯` (a goal that groups features) or `ERROR ❌` (an error message or crash, now `BUGFIX 🔨`). `REVIEW 📝` without a second word is a code review.

## In reports

Reports put a status with its own symbol in front of every issue and pull request, for example `[DONE]✅` or `[MERGED]🟪`. All of them: [Status and Reports](Workflow-Status-and-Reports).

## In release posts

Release posts group the changes by label, not by title:

| Symbol | Section | Label |
|---|---|---|
| ✨ | New features | `type: feature` |
| 🔧 | Improvements | `type: enhancement` |
| 🛠️ | Editor | `area: editor` |
| ⚡ | Performance | `topic: performance` |
| ⚠️ | Breaking changes | `flag: breaking` |
