# Planned 0.3.3, target 2: Array of nested objects

*Part of [Planned: Version 0.3.3](Planned-Version-0.3.3). Rules: [Values and rules](Planned-0.3.3-Values-And-Rules). Other targets: [array of records](Planned-0.3.3-Target-Array-Of-Records) · [dictionary](Planned-0.3.3-Target-Dictionary) · [resource](Planned-0.3.3-Target-Resource) · [node](Planned-0.3.3-Target-Node).*

<!-- toc -->
**Contents**

1\. [The goal](#the-goal)<br>
2\. [The classes](#the-classes)<br>
3\. [In code](#in-code)<br>
4\. [In the editor](#in-the-editor)<br>
5\. [The same two quests in every format](#the-same-two-quests-in-every-format)<br>
&emsp;5.1\. [JSON](#json)<br>
&emsp;5.2\. [YAML](#yaml)<br>
&emsp;5.3\. [TOML](#toml)<br>
&emsp;5.4\. [XML](#xml)<br>
&emsp;5.5\. [INI](#ini)<br>
&emsp;5.6\. [CSV](#csv)<br>
&emsp;5.7\. [SQLite](#sqlite)<br>
&emsp;5.8\. [Binary layout](#binary-layout)<br>
6\. [Reading back](#reading-back)<br>
7\. [Requirements](#requirements)
<!-- /toc -->

## The goal

An array of objects that hold other objects is written in every format, and comes back complete. A format that nests writes the objects inside each other. A flat format writes one table per list; each row of an inner table names the object it belongs to in a `parent` column. Nothing is dropped and nothing is refused.

The example: a `Quest` holds one `QuestReward` (one object inside) and a list of `QuestObjective` (a list of objects inside).

```mermaid
flowchart LR
    Q[Quest<br>id, title, level, repeatable] --> R[reward: QuestReward<br>gold, experience, item_id]
    Q --> O[objectives: Array of QuestObjective<br>kind, target, count]
```

## The classes

GDScript:

```gdscript
class_name Quest
extends Resource

@export var id: StringName
@export var title: String
@export var level: int
@export var repeatable: bool
@export var reward: QuestReward
@export var objectives: Array[QuestObjective]
```

```gdscript
class_name QuestReward
extends Resource

@export var gold: int
@export var experience: int
@export var item_id: StringName
```

```gdscript
class_name QuestObjective
extends Resource

enum Kind { KILL, COLLECT, TALK }

@export var kind: Kind
@export var target: StringName
@export var count: int = 1
```

C#:

```csharp
[GlobalClass]
public partial class Quest : Resource
{
	[Export] public StringName Id { get; set; }
	[Export] public string Title { get; set; }
	[Export] public int Level { get; set; }
	[Export] public bool Repeatable { get; set; }
	[Export] public QuestReward Reward { get; set; }
	[Export] public Godot.Collections.Array<QuestObjective> Objectives { get; set; }
}

[GlobalClass]
public partial class QuestReward : Resource
{
	[Export] public int Gold { get; set; }
	[Export] public int Experience { get; set; }
	[Export] public StringName ItemId { get; set; }
}

[GlobalClass]
public partial class QuestObjective : Resource
{
	public enum ObjectiveKind { Kill, Collect, Talk }

	[Export] public ObjectiveKind Kind { get; set; }
	[Export] public StringName Target { get; set; }
	[Export] public int Count { get; set; } = 1;
}
```

The reward names its item by `item_id`, not by an `Item` object. That is the flat way to point at another record, and it keeps the item list and the quest list two separate files.

## In code

```gdscript
var text := JSONSerializer.serialize(quests)                      # one text, objects inside each other
var back: Array[Quest] = []
JSONDeserializer.deserialize_into(text, back)

CSVSerializer.serialize_to_file("user://quests.csv", quests)      # writes quests.csv and quests.objectives.csv
CSVDeserializer.deserialize_from_file_into("user://quests.csv", back)  # reads both

var tables: Dictionary = CSVSerializer.serialize_tables(quests)   # { "quests": "...", "quests.objectives": "..." }
CSVDeserializer.deserialize_tables_into(tables, back)
```

```csharp
string text = JsonSerializer.Serialize(quests);
var back = JsonDeserializer.Deserialize<Godot.Collections.Array<Quest>>(text);

CsvSerializer.SerializeToFile("user://quests.csv", quests);
var fromCsv = CsvDeserializer.DeserializeFromFile<Godot.Collections.Array<Quest>>("user://quests.csv");
```

A flat format has more than one table here, so one text is not enough. `serialize_to_file()` writes all tables next to each other; `serialize_tables()` returns them by name. `serialize()` on a flat format returns an empty text and an error that names `serialize_tables()` when the value needs more than one table.

## In the editor

The same right-click menu as for a flat array. When the format is flat and the array has lists of objects inside, the dialog shows every file or table it will write before it writes.

![The dialog lists the files a flat format writes](images/Planned-0.3.3/nested-files-dialog.png)

A format that nests opens in the [Tree dock](Planned-Version-0.3.3#editor-tree-dock); each table of a flat format opens in the [Tables dock](Planned-Version-0.3.3#editor-tables-dock).

## The same two quests in every format

### JSON

```json
[
	{
		"id": "rat_problem",
		"title": "A Rat Problem",
		"level": 1,
		"repeatable": false,
		"reward": { "gold": 50, "experience": 120, "item_id": "health_potion" },
		"objectives": [
			{ "kind": "kill", "target": "rat", "count": 5 },
			{ "kind": "talk", "target": "innkeeper", "count": 1 }
		]
	},
	{
		"id": "iron_delivery",
		"title": "Iron for the Smith",
		"level": 3,
		"repeatable": true,
		"reward": { "gold": 200, "experience": 300, "item_id": "iron_sword" },
		"objectives": [
			{ "kind": "collect", "target": "iron_ore", "count": 10 }
		]
	}
]
```

### YAML

```yaml
- id: rat_problem
  title: A Rat Problem
  level: 1
  repeatable: false
  reward:
    gold: 50
    experience: 120
    item_id: health_potion
  objectives:
    - kind: kill
      target: rat
      count: 5
    - kind: talk
      target: innkeeper
      count: 1
- id: iron_delivery
  title: Iron for the Smith
  level: 3
  repeatable: true
  reward:
    gold: 200
    experience: 300
    item_id: iron_sword
  objectives:
    - kind: collect
      target: iron_ore
      count: 10
```

### TOML

```toml
[[quests]]
id = "rat_problem"
title = "A Rat Problem"
level = 1
repeatable = false

[quests.reward]
gold = 50
experience = 120
item_id = "health_potion"

[[quests.objectives]]
kind = "kill"
target = "rat"
count = 5

[[quests.objectives]]
kind = "talk"
target = "innkeeper"
count = 1

[[quests]]
id = "iron_delivery"
title = "Iron for the Smith"
level = 3
repeatable = true

[quests.reward]
gold = 200
experience = 300
item_id = "iron_sword"

[[quests.objectives]]
kind = "collect"
target = "iron_ore"
count = 10
```

### XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<quests>
	<record id="rat_problem" title="A Rat Problem" level="1" repeatable="false">
		<reward gold="50" experience="120" item_id="health_potion"/>
		<objectives>
			<record kind="kill" target="rat" count="5"/>
			<record kind="talk" target="innkeeper" count="1"/>
		</objectives>
	</record>
	<record id="iron_delivery" title="Iron for the Smith" level="3" repeatable="true">
		<reward gold="200" experience="300" item_id="iron_sword"/>
		<objectives>
			<record kind="collect" target="iron_ore" count="10"/>
		</objectives>
	</record>
</quests>
```

### INI

One object inside is a section below the object it belongs to (`[0/reward]`); a list inside is a group of numbered sections (`[0/objectives/0]`).

```ini
[0]
id=rat_problem
title=A Rat Problem
level=1
repeatable=false

[0/reward]
gold=50
experience=120
item_id=health_potion

[0/objectives/0]
kind=kill
target=rat
count=5

[0/objectives/1]
kind=talk
target=innkeeper
count=1

[1]
id=iron_delivery
title=Iron for the Smith
level=3
repeatable=true

[1/reward]
gold=200
experience=300
item_id=iron_sword

[1/objectives/0]
kind=collect
target=iron_ore
count=10
```

### CSV

The reward is spread into columns. The objectives are their own file. `quests.csv` owns an inner table and no key is named, so it gets the column `index`; `parent` holds the index of the quest. Sorting or deleting rows by hand does not break the link.

`quests.csv`:

```csv
index,id,title,level,repeatable,reward.gold,reward.experience,reward.item_id
0,rat_problem,A Rat Problem,1,false,50,120,health_potion
1,iron_delivery,Iron for the Smith,3,true,200,300,iron_sword
```

`quests.objectives.csv`:

```csv
parent,kind,target,count
0,kill,rat,5
0,talk,innkeeper,1
1,collect,iron_ore,10
```

### SQLite

Two tables in the same database, linked the same way. Appending more quests later continues `index` after the highest value in the table.

With a key named in the options (`options.key = "id"`), no `index` is written and `parent` holds the id of the quest (`rat_problem`).

```sql
CREATE TABLE "quests" (
	"index" INTEGER,
	"id" TEXT,
	"title" TEXT,
	"level" INTEGER,
	"repeatable" INTEGER,
	"reward.gold" INTEGER,
	"reward.experience" INTEGER,
	"reward.item_id" TEXT
);
```

| index | id | title | level | repeatable | reward.gold | reward.experience | reward.item_id |
|---|---|---|---|---|---|---|---|
| 0 | rat_problem | A Rat Problem | 1 | 0 | 50 | 120 | health_potion |
| 1 | iron_delivery | Iron for the Smith | 3 | 1 | 200 | 300 | iron_sword |

```sql
CREATE TABLE "quests.objectives" (
	"parent" INTEGER,
	"kind" TEXT,
	"target" TEXT,
	"count" INTEGER
);
```

| parent | kind | target | count |
|---|---|---|---|
| 0 | kill | rat | 5 |
| 0 | talk | innkeeper | 1 |
| 1 | collect | iron_ore | 10 |

### Binary layout

Two files, each with its own `BinaryLayout`.

`quests.bin`, 2 records of 130 bytes = 260 bytes:

| Field | Stored as | Bytes |
|---|---|---|
| `index` | `int64` | 8 |
| `id` | text (UTF-8) | 24 |
| `title` | text (UTF-8) | 48 |
| `level` | `int64` | 8 |
| `repeatable` | `uint8` | 1 |
| `reward` (present) | `uint8`: 1 when the object exists, 0 for `null` | 1 |
| `reward.gold` | `int64` | 8 |
| `reward.experience` | `int64` | 8 |
| `reward.item_id` | text (UTF-8) | 24 |
| | **one record** | **130** |

`quests.objectives.bin`, 3 records of 44 bytes = 132 bytes:

| Field | Stored as | Bytes |
|---|---|---|
| `parent` | `int64` | 8 |
| `kind` | `int32` (number of the enum value) | 4 |
| `target` | text (UTF-8) | 24 |
| `count` | `int64` | 8 |
| | **one record** | **44** |

## Reading back

```mermaid
flowchart TD
    A[Read the main table] --> B[One Quest per row]
    B --> C[Columns reward.* fill the QuestReward of the row]
    A --> D[Read every table named main.variable]
    D --> E[Group rows by parent, keep their order in the file]
    E --> F[Append each row to objectives of the quest whose index or key is parent]
```

- The class of `reward` and of the entries of `objectives` comes from the declared types of `Quest`.
- A row whose `parent` names no record is reported and skipped; the other rows are read.
- A missing child table gives empty lists and a warning.

## Requirements

| ID | Requirement |
|---|---|
| T2-1 | The two quests of this page, written with `serialize_to_file()` to `quests.<ending>` with default options, give byte for byte the files and tables shown on this page. |
| T2-2 | `deserialize_from_file_into()` of each result into an empty `Array[Quest]` gives two quests; every variable of every quest, reward and objective is `==` to the original, and the objectives keep their order. |
| T2-3 | A flat format writes one table per list of objects, named `<table>.<variable>` in all three flat formats, with `parent` as its first column. Lists inside lists repeat the rule (`quests.objectives.hints`); a test with three levels reads back equal. |
| T2-4 | One object inside an object is spread into the row of the object it belongs to in a flat format; it never becomes a table of its own. |
| T2-5 | A `reward` that is `null` reads back as `null` in every format, as the table "Empty, null and missing" defines. The one stated exception is CSV with an object whose variables are all empty texts. |
| T2-6 | `serialize()` of a flat format returns an empty text and an error that names `serialize_tables()` when the value needs more than one table. |
| T2-7 | The editor lists every file or table before it writes. All files are written under temporary names and renamed at the end; when a step fails, the dialog names the files that were replaced and the ones that were not. SQLite writes all tables in one transaction. |
| T2-8 | After shuffling the rows of every table of a flat result, reading gives the same outer rows for all inner rows. After appending the same two quests to existing SQLite tables, the new objectives belong to the new quests. |

- Concept: [#826](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/826)
