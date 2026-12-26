# Issue symbols

The title of an issue starts with its symbol alone; the word stands in the first line of its text. Example: `💻 Implement the resource class VideoCommand`, and its first line `> CODE 💻 · Child of #40 - Before #43 - After #41`. The label names the type too. A pull request has the symbol and the title of its issue.

<!-- toc -->
**Contents**

1\. [In issue titles](#in-issue-titles)<br>
2\. [In older issues](#in-older-issues)<br>
3\. [In reports](#in-reports)<br>
4\. [In release posts](#in-release-posts)
<!-- /toc -->

## In issue titles

Every symbol belongs to one type. *File* shows the form on GitHub, *create* opens a new issue with it.

| Symbol | Word | What it is | Form | Example |
|---|---|---|---|---|
| ⏱️ | `TRACKER` | One version: goal, date and its features in working order | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/tracker.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=tracker.yml) | `⏱️ Track release 0.4.0` |
| 🧩 | `EPIC` | One big thing, always split into at least two features, no tasks of its own | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/epic.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=epic.yml) | `🧩 Support data-driven content from tables to dialogue` |
| 📐 | `SPECS` | The promise changes: other behavior, a name renamed or removed | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/specs.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=specs.yml) | `📐 Rename crossfade_to() to transition_to() in all audio players` |
| ✨ | `FEATURE` | Something new: one goal in plain words, its plan, its decisions and its tasks | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/feature.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=feature.yml) | `✨ Support large data tables in the editor` |
| 📈 | `ENHANCEMENT` | Something that exists can do more, or is clearer to use | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/enhancement.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=enhancement.yml) | `📈 Allow the stopwatch to pause together with the game` |
| ❌ | `BUGFIX` | Wrong behavior, an error message, a crash or a freeze; alone or as a task | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/bugfix.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=bugfix.yml)<br>[file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/bug.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=bug.yml) | `❌ Fix the wrong row in the data table when it is sorted` |
| ♻️ | `REFACTOR` | The code is rebuilt, nobody outside notices | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/refactor.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=refactor.yml) | `♻️ Restructure the audio players so that they share one fade` |
| ⚡ | `PERFORMANCE` | Something that exists gets measurably better, or a measured requirement is missed | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/optimize.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=optimize.yml)<br>[file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/performance.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=performance.yml) | `⚡ Optimize the search in data tables with many rows` |
| ✏️ | `PROOF` | A claim is checked: confirmed, refuted or partly | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/proof.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=proof.yml) | `✏️ Check whether the code architecture is data-oriented` |
| 🖼️ | `MOCKUP` | How it looks: a picture of every screen in every state | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/mockup.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=mockup.yml) | `🖼️ Sketch the Data Table dock with row headers` |
| 📄 | `DOCS` | How you use it: links the class pages and the guide, written before the code | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/docs.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=docs.yml) | `📄 Document data tables in the wiki` |
| ✅ | `REQUIREMENTS` | What must be true, numbered, each with its proof | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/requirements.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=requirements.yml) | `✅ Collect the requirements of data tables` |
| 🧠 | `BRAINSTORM` | Ideas, wishes and limits, no decision yet | - | `🧠 Collect ideas for data tables` |
| ✒️ | `RESEARCH` | Does it exist already, which parts help | - | `✒️ Research table editors in other engines` |
| 💡 | `CONCEPT` | How it works | - | `💡 Design the loading of large tables` |
| 🔢 | `DATAMODEL` | Data structures with fields, types, bytes and example records | - | `🔢 Define the table row` |
| 🤝 | `CONTRACT` | One class page per class, with its job and every public name | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/contract.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=contract.yml) | `🤝 Define the public names of data tables` |
| 💻 | `CODE` | Classes with their unit tests | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/code.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=code.yml) | `💻 Implement the resource class VideoCommand` |
| 🧱 | `UI/UX` | Controls, inspectors, docks, windows, exactly as the MOCKUP | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/ui.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=ui.yml) | `🧱 Implement the control class TimeSpanPicker` |
| 🎨 | `ART` | Images and 3D models | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/asset.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=asset.yml) | `🎨 Create the icons of the PianoRoll control` |
| 🔊 | `AUDIO` | Music and sounds | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/audio.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=audio.yml) | `🔊 Create the click sound of the CallablePad` |
| 📦 | `FILES` | Scenes, resources, test project | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/files.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=files.yml) | `📦 Create the example scene of the TimeSpanPicker` |
| ☑️ | `UNIT-TESTS` | Every test of the feature runs on the common build and is green | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/unit-tests.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=unit-tests.yml) | `☑️ Run every test of the feature: row headers` |
| 🔍 | `REVIEW CODE` | UI as in the MOCKUP, code as in the documentation; mistakes and slow places | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/review-code.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=review-code.yml) | `🔍 Review row headers` |
| 🎮 | `PLAYTEST` | The whole feature is played on the common build: usability | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/playtest.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=playtest.yml) | `🎮 Test the whole feature: row headers` |
| 🎯 | `FINALIZE` | Cleanup, docs checked, release line, the report | [file](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/blob/truely-godot-engine/.github/ISSUE_TEMPLATE/finalize.yml) · [create](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/new?template=finalize.yml) | `🎯 Finalize large data tables` |

Every task is a real sub-issue of its feature, and every feature of its tracker. Tasks are done in the order they are listed.

- **Two forms:** the first of `BUGFIX` is for a mistake of its own, the second for one found while a feature is built. The first of `PERFORMANCE` is for something that gets faster, the second for a measurement.
- **Comments, not issues:** `BRAINSTORM 🧠`, `RESEARCH ✒️`, `DATAMODEL 🔢`, `DECISIONS ❓` and `CONCEPT 💡` are the first comments of a FEATURE. They have no form. Older features have them as issues.

## In older issues

Issues of before had the word in front of the symbol, and some types had another symbol or word:

| Before | Now |
|---|---|
| `SPECS 📜` | 📐 `SPECS` |
| `FEATURE 📦` | ✨ `FEATURE` |
| `ENHANCEMENT 🔧` | 📈 `ENHANCEMENT` |
| `BUGFIX 🔨`, `ERROR ❌` | ❌ `BUGFIX` |
| `OPTIMIZE ⚡` | ⚡ `PERFORMANCE` |
| `MOCKUP 📐` | 🖼️ `MOCKUP` |
| `DOCS 📚` | 📄 `DOCS` |
| `UI/UX 🎨`, `UI 🎨` | 🧱 `UI/UX` |
| `ART 🧱`, `ASSET 🧱` | 🎨 `ART` |
| `FILES 📁` | 📦 `FILES` |
| `TESTS ✅` | ☑️ `UNIT-TESTS` |
| `REVIEW CODE 📝`, `REVIEW 🔍`, `REVIEW 📝`, `REVIEW FEATURE 📝` | 🔍 `REVIEW CODE` |
| `FINALIZE 🏁` | 🎯 `FINALIZE` |

Words without a type of now: `TASK 📌` (now one of the kinds of tasks), `ITERATE 🔁` (now a new task), `UXREVIEW 👀` (now part of each UI/UX task), `PATHS 📂` (now the files named in each task), `APPROVE FEATURE 📝`, `APPROVE TASKS 📌`, `APPROVE COMPLETION 📝`, `REVIEW PLAN` and `REVIEW TASKS` (approvals of before) and `MILESTONE 🎯` (a goal that groups features).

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
