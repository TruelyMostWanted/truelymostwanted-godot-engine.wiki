# Issue symbols

Every issue title starts with a role word and its symbol, then the title: `CODE 💻 Load tables in the background in the Data Table dock`. The role tells what kind of issue it is and where it sits: tracker, feature, or one of the three chapters of a feature (planning, implementation, validation). The first line of the issue repeats it as a tag, with a link to its parent.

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
| `EPIC 🧩` | Epic | child of the tracker: a goal too large for one feature text | `EPIC 🧩 Support data-driven content from tables to dialogue` |
| `BRAINSTORM 🧠` | Idea collection | chapter 1: ideas, wishes and limits, no decision yet | `BRAINSTORM 🧠 Collect ideas for an in-game inventory UI` |
| `RESEARCH ✒️` | Research | chapter 1: does it exist already, which parts help | `RESEARCH ✒️ Research how other engines load large tables` |
| `REQUIREMENTS ✅` | Requirements | chapter 1: what must be true, numbered, each with its proof | `REQUIREMENTS ✅ Define what must work for row headers and matrix tables` |
| `CONCEPT 💡` | Concept | chapter 1: how it works, options, decision | `CONCEPT 💡 Design row headers and matrix tables` |
| `MOCKUP 📐` | Mockup | chapter 1: wireframes per state, scene tree | `MOCKUP 📐 Sketch the Data Table dock with row headers` |
| `DATAMODEL 🔢` | Data model | chapter 1: data structures with fields, C++ types, bytes and example records | `DATAMODEL 🔢 Define DataOperation for undo and redo of table edits` |
| `CONTRACT 🤝` | Contract | chapter 1: links one wiki class page per class with its job and every public name | `CONTRACT 🤝 Name the API of DataTableReader` |
| `DOCS 📚` | Docs | chapter 1: the guide, written before the code and checked in chapter 3 | `DOCS 📚 Document data tables in the wiki` |
| `REVIEW PLAN 📝` | Plan review | last issue of chapter 1: does the human approve the plan? Marking it as Done is enough, then chapter 2 starts | `REVIEW PLAN 📝 Approve the plan of TimeSpan` |
| `CODE 💻` | Code task | chapter 2: one module of code with its unit tests | `CODE 💻 Load tables in the background in the Data Table dock` |
| `ASSET 🧱` | Asset task | chapter 2: images, music, sound, 3D models with their license | `ASSET 🧱 Create the editor icons of the data docks` |
| `UI 🎨` | UI task | chapter 2: one UI module, a Control scene as PackedScene | `UI 🎨 Build the row header bar of the Data Table dock` |
| `PLAYTEST 🎮` | Playtest | chapter 3: round 1 by the AI with a report, round 2 by a person | `PLAYTEST 🎮 Playtest row headers and matrix tables` |
| `BUGFIX 🔨` | Bugfix | chapter 3: wrong behaviour, error message or crash | `BUGFIX 🔨 Fix duplicate keys not shown in the row header` |
| `PERFORMANCE ⚡` | Measurement | chapter 3: expected vs. measured numbers | `PERFORMANCE ⚡ Measure loading a table with 100 000 rows` |
| `REVIEW CODE 📝` | Code review | chapter 3: the code against chapter 1 | `REVIEW CODE 📝 Review row headers and matrix tables` |
| `UXREVIEW 👀` | UI/UX review | chapter 3: the UI against mockup and concept | `UXREVIEW 👀 Review the Data Table dock against its mockup` |
| `ITERATE 🔁` | Iteration | chapter 3: a change wanted after seeing the result | `ITERATE 🔁 Rework the column picker after the playtest` |
| `FINALIZE 🏁` | Finalize | chapter 3: cleanup, glossary, changelog line | `FINALIZE 🏁 Finalize large data tables` |

Every task is a real sub-issue of its feature, and every feature of its tracker. Tasks are done in the order they are listed. Why the issues are split this way: [Agentic AI Workflow](Agentic-AI-Workflow).

Older issues may still carry `TESTS ✅` (the test plan, now `REQUIREMENTS ✅`), `MILESTONE 🎯` (a goal that groups features) or `ERROR ❌` (an error message or crash, now `BUGFIX 🔨`). `REVIEW 📝` without a second word is a code review, now `REVIEW CODE 📝`.

## In release posts

Release posts group the changes by label, not by title:

| Symbol | Section | Label |
|---|---|---|
| ✨ | New features | `type: feature` |
| 🔧 | Improvements | `type: enhancement` |
| 🛠️ | Editor | `area: editor` |
| ⚡ | Performance | `topic: performance` |
| ⚠️ | Breaking changes | `flag: breaking` |
