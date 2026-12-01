# Issue symbols

Every issue title starts with a role word and its symbol, then the title: `CODE 💻 Load tables in the background in the Data Table dock`. The role tells what kind of issue it is and where it sits in the tree of a feature. The first line of the issue repeats it as a tag, with a link to its parent.

<!-- toc -->
**Contents**

1\. [In issue titles](#in-issue-titles)<br>
2\. [In release posts](#in-release-posts)
<!-- /toc -->

## In issue titles

| Prefix | Kind | Place in the tree | Example |
|---|---|---|---|
| `TRACKER ⏱️` | Tracker | top: order and log of a release | `TRACKER ⏱️ Track release 0.2.3: data docks, load progress, dialogue` |
| `MILESTONE 🎯` | Milestone | top: a goal that groups features | `MILESTONE 🎯 Ship the data docks` |
| `FEATURE 📦` | Feature | parent of the issues below | `FEATURE 📦 Support large data tables in the editor` |
| `BRAINSTORM 🧠` | Idea collection | before a concept: open ideas, no decision yet | `BRAINSTORM 🧠 Collect ideas for an in-game inventory UI` |
| `CONCEPT 💡` | Concept | child of a feature: data model, API, sketches, open questions | `CONCEPT 💡 Design row headers and matrix tables` |
| `DATAMODEL 🔢` | Data model | child of a concept when new classes, resources, enums or formats come in: fields, types, ownership, API sketch; CODE issues build on it | `DATAMODEL 🔢 Define DataOperation for undo and redo of table edits` |
| `CODE 💻` | Implementation | child of a feature or concept: the code | `CODE 💻 Load tables in the background in the Data Table dock` |
| `PERFORMANCE ⚡` | Measurement / optimization | child of a feature or concept: expected vs. measured numbers | `PERFORMANCE ⚡ Measure today's parsers for JSON, XML, YAML, TOML, CSV and INI` |
| `RESEARCH ✒️` | Free analysis | standalone: gaps, comparisons, proposals; result = new FEATURE / CONCEPT issues | `RESEARCH ✒️ Find features a game engine should have that are missing or incomplete` |
| `TESTS ✅` | Tests | child of a feature or concept: unit tests and test-project checks in GDScript and C# | `TESTS ✅ Test row headers and matrix tables in every file format` |
| `REVIEW 📝` | Review | child of a feature or concept: code or concept review | `REVIEW 📝 Review row headers and matrix tables` |
| `PLAYTEST 🎮` | Playtest | child of a feature or concept: scripted editor test with screenshots | `PLAYTEST 🎮 Playtest row headers and matrix tables` |
| `BUGFIX 🔨` | Bugfix | child of a feature or concept: wrong behaviour found later | `BUGFIX 🔨 Fix duplicate keys not shown in the row header` |
| `ERROR ❌` | Error fix | child of a feature or concept: an error message, exception or crash | `ERROR ❌ Fix "UndoRedo history mismatch" when setting a row header` |

Children are real sub-issues of their parent and are done in the parent's order.

## In release posts

Release posts group the changes by label, not by title:

| Symbol | Section | Label |
|---|---|---|
| ✨ | New features | `type: feature` |
| 🔧 | Improvements | `type: enhancement` |
| 🛠️ | Editor | `area: editor` |
| ⚡ | Performance | `topic: performance` |
| ⚠️ | Breaking changes | `flag: breaking` |
