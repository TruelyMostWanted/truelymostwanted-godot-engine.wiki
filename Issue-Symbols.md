# Issue symbols

Every issue title starts with one symbol. It tells what kind of issue it is and where it sits in the tree of a feature. The first line of the issue repeats it as a tag, with a link to its parent.

## In issue titles

| Symbol | Kind | Place in the tree | Example |
|---|---|---|---|
| ⏱️ | Tracker | top: order and log of a release | `⏱️ Track release 0.2.3: data docks, load progress, dialogue` |
| 🎯 | Milestone | top: a goal that groups features | `🎯 Ship the data docks` |
| 📦 | Feature | parent of the issues below | `📦 Support large data tables in the editor` |
| 💡 | Concept | child of a feature: data model, API, sketches, open questions | `💡 Design row headers and matrix tables` |
| 💻 | Implementation | child of a feature or concept: the code | `💻 Load tables in the background in the Data Table dock` |
| ⚡ | Measurement / optimization | child of a feature or concept: expected vs. measured numbers | `⚡ Measure today's parsers for JSON, XML, YAML, TOML, CSV and INI` |
| 📝 | Review | child of a feature or concept: code or concept review | `📝 Review row headers and matrix tables` |
| 🎮 | Playtest | child of a feature or concept: scripted editor test with screenshots | `🎮 Playtest row headers and matrix tables` |
| ❌ | Bugfix | child of a feature or concept: a defect found later | `❌ Fix duplicate keys not shown in the row header` |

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
