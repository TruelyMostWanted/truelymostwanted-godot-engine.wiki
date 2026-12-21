# Issue symbols

Every issue title starts with a role word and its symbol, then the title: `CODE 💻 Implement the resource class VideoCommand`. The role tells what kind of issue it is and where it sits: tracker, feature, or one of the [six phases](Agentic-AI-Workflow#the-six-phases) of a feature. The first line of the issue repeats it as a tag, with a link to its parent.

<!-- toc -->
**Contents**

1\. [In issue titles](#in-issue-titles)<br>
2\. [In release posts](#in-release-posts)
<!-- /toc -->

## In issue titles

| Prefix | Kind | Place in the tree | Example |
|---|---|---|---|
| `TRACKER ⏱️` | Tracker | top: one version with its goal, date and features in order | `TRACKER ⏱️ Track release 0.2.3: data docks, load progress, dialogue` |
| `FEATURE 📦` | Feature | child of the tracker: one goal in plain words, tracks its tasks | `FEATURE 📦 Support large data tables in the editor` |
| `EPIC 🧩` | Epic | child of the tracker: one big thing, always split into at least two features, no tasks of its own | `EPIC 🧩 Support data-driven content from tables to dialogue` |
| `BRAINSTORM 🧠` | Idea collection | phase 1: ideas, wishes and limits, no decision yet | `BRAINSTORM 🧠 Collect ideas for an in-game inventory UI` |
| `RESEARCH ✒️` | Research | phase 1: does it exist already, which parts help | `RESEARCH ✒️ Research how other engines load large tables` |
| `REQUIREMENTS ✅` | Requirements | phase 1: what must be true, numbered, each with its proof | `REQUIREMENTS ✅ Define what must work for row headers and matrix tables` |
| `CONCEPT 💡` | Concept | phase 1: how it works, options, decision | `CONCEPT 💡 Design row headers and matrix tables` |
| `MOCKUP 📐` | Mockup | phase 1: wireframes per state, scene tree | `MOCKUP 📐 Sketch the Data Table dock with row headers` |
| `DATAMODEL 🔢` | Data model | phase 1: data structures with fields, C++ types, bytes and example records | `DATAMODEL 🔢 Define DataOperation for undo and redo of table edits` |
| `CONTRACT 🤝` | Contract | phase 1: links one wiki class page per class with its job and every public name | `CONTRACT 🤝 Name the API of DataTableReader` |
| `DOCS 📚` | Docs | phase 1: the guide, written before the code and checked in phase 6 | `DOCS 📚 Document data tables in the wiki` |
| `REVIEW PLAN 📝` | Plan review | last issue of phase 1: does the human approve the plan? Marking it as Done is enough, then phase 2 starts | `REVIEW PLAN 📝 Approve the plan of TimeSpan` |
| `REVIEW TASKS 📌` | Task review | phase 2: the list of tasks in order. Done means building starts | `REVIEW TASKS 📌 Check the tasks of TimeSpan` |
| `CODE 💻` | Task: code | phases 3 and 4: classes with their unit tests, one pull request (`type: code`) | `CODE 💻 Implement the resource class VideoCommand` |
| `UI/UX 🎨` | Task: UI | phases 3 and 4: controls, inspectors, docks, windows, exactly as the mockup (`type: ui`) | `UI/UX 🎨 Implement the control class TimeSpanPicker` |
| `ART 🧱` | Task: art | phases 3 and 4: images, 3D models, audio, video (`type: asset`) | `ART 🧱 Create the icons of the PianoRoll control` |
| `FILES 📁` | Task: files | phases 3 and 4: scenes and resources (`type: files`) | `FILES 📁 Create the example scene of the TimeSpanPicker` |
| `PLAYTEST 🎮` | Playtest | phase 5: the whole feature, played by the AI with a report | `PLAYTEST 🎮 Playtest row headers and matrix tables` |
| `BUGFIX 🔨` | Bugfix | found after the merge: wrong behaviour, error message or crash | `BUGFIX 🔨 Fix duplicate keys not shown in the row header` |
| `PERFORMANCE ⚡` | Measurement | phase 5: expected against measured, optimized until the goal is reached | `PERFORMANCE ⚡ Measure loading a table with 100 000 rows` |
| `REVIEW CODE 📝` | Code review | phase 5: once per feature, mistakes and slow places | `REVIEW CODE 📝 Review row headers and matrix tables` |
| `REVIEW FEATURE 📝` | Feature review | phase 5: does the human approve the whole feature? | `REVIEW FEATURE 📝 Check the result of TimeSpan` |
| `FINALIZE 🏁` | Finalize | phase 6: cleanup, docs checked, changelog line | `FINALIZE 🏁 Finalize large data tables` |

Every task is a real sub-issue of its feature, and every feature of its tracker. Tasks are done in the order they are listed. Why the issues are split this way: [Agentic AI Workflow](Agentic-AI-Workflow).

Older issues may still carry `TASK 📌` (now one of the four kinds), `UI 🎨` (now `UI/UX 🎨`), `ASSET 🧱` (now `ART 🧱`), `ITERATE 🔁` (now a new task), `UXREVIEW 👀` (now part of each UI/UX task), `TESTS ✅` (the test plan, now `REQUIREMENTS ✅`), `MILESTONE 🎯` (a goal that groups features) or `ERROR ❌` (an error message or crash, now `BUGFIX 🔨`). `REVIEW 📝` without a second word is a code review.

## In release posts

Release posts group the changes by label, not by title:

| Symbol | Section | Label |
|---|---|---|
| ✨ | New features | `type: feature` |
| 🔧 | Improvements | `type: enhancement` |
| 🛠️ | Editor | `area: editor` |
| ⚡ | Performance | `topic: performance` |
| ⚠️ | Breaking changes | `flag: breaking` |
