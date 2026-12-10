# Planned 0.3.3, target 5: Node and node tree

*Part of [Planned: Version 0.3.3](Planned-Version-0.3.3). Rules: [Values and rules](Planned-0.3.3-Values-And-Rules). Other targets: [array of records](Planned-0.3.3-Target-Array-Of-Records) · [array of nested objects](Planned-0.3.3-Target-Array-Of-Nested-Objects) · [dictionary](Planned-0.3.3-Target-Dictionary) · [resource](Planned-0.3.3-Target-Resource).*

<!-- toc -->
**Contents**

1\. [The goal](#the-goal)<br>
2\. [The example](#the-example)<br>
3\. [What a row holds](#what-a-row-holds)<br>
4\. [In code](#in-code)<br>
5\. [In the editor](#in-the-editor)<br>
6\. [The same three nodes in every format](#the-same-three-nodes-in-every-format)<br>
&emsp;6.1\. [JSON](#json)<br>
&emsp;6.2\. [YAML](#yaml)<br>
&emsp;6.3\. [TOML](#toml)<br>
&emsp;6.4\. [XML](#xml)<br>
&emsp;6.5\. [INI](#ini)<br>
&emsp;6.6\. [CSV](#csv)<br>
&emsp;6.7\. [SQLite](#sqlite)<br>
&emsp;6.8\. [Binary layout](#binary-layout)<br>
7\. [One node alone](#one-node-alone)<br>
8\. [Requirements](#requirements)
<!-- /toc -->

## The goal

Chosen variables of the nodes of a scene become one table, in every format, and a changed table is written back to the nodes. A level designer balances all spawners of a level in a spreadsheet; a tool reads every chest of the game.

This is not a scene format. A data file never creates, deletes or moves nodes; `.tscn` stays the way to save a scene. The node table of today (**Create Node Table** and **Apply Node Table** in the Scene dock) becomes this target, with every format instead of one.

## The example

A level with two spawners and a chest. The table holds the position of each node and the variables of its script.

```text
Level (Node2D)
├─ Spawners (Node2D)
│  ├─ RatSpawner (Marker2D, spawner.gd)
│  └─ BatSpawner (Marker2D, spawner.gd)
└─ Chests (Node2D)
   └─ Chest (Area2D, chest.gd)
```

```gdscript
# res://level/spawner.gd
extends Marker2D

@export var enemy_id: StringName
@export var count: int = 1
@export var interval: float = 1.0
```

```gdscript
# res://level/chest.gd
extends Area2D

@export var item_id: StringName
@export var locked: bool
```

## What a row holds

Every row starts with three fixed values, then the chosen variables:

| Value | Content | Used when reading back |
|---|---|---|
| `node_path` | path of the node, relative to the node I serialized | finds the node |
| `type` | class of the node (`Marker2D`) | checked: a different class skips the row with a warning |
| `script` | path of its script, empty without one | not used |
| chosen variables | by the [rules for values](Planned-0.3.3-Values-And-Rules) | written to the node |

`type` and `script` are values of the row like any other. They describe the node for the person who reads the table; the engine never builds an object from them.

Which nodes and which variables: a `PropertySelection` names node classes (`Marker2D`, `Area2D`) and variables (`position`, `enemy_id`, ...). Without one, every node with a script is a row, with the stored variables of its script. A node that lacks a chosen variable leaves it out (empty cell).

## In code

The step from nodes to records is shared; any format writes the records.

```gdscript
var selection := PropertySelection.new()
selection.classes = ["Marker2D", "Area2D"]
selection.properties = ["position", "enemy_id", "count", "interval", "item_id", "locked"]

var records: Array[Dictionary] = NodeRecords.collect($Level, selection)
CSVSerializer.serialize_to_file("res://level/nodes.csv", records)

var changed: Array = CSVDeserializer.deserialize_from_file("res://level/nodes.csv")   # no type: plain values
var result := NodeRecords.apply($Level, changed)                # result.get_warnings(): rows that found no node
```

```csharp
var records = NodeRecords.Collect(GetNode("Level"), selection);
CsvSerializer.SerializeToFile("res://level/nodes.csv", records);

var changed = CsvDeserializer.DeserializeFromFile("res://level/nodes.csv");
DataResult result = NodeRecords.Apply(GetNode("Level"), changed);
```

`NodeRecords` lives next to the scene tree, not in a format module. `apply()` groups `position.x` and `position.y` back into `position` and converts each text by the type of the node's variable, so it needs no `DataLayout`.

One node alone is one record, like a resource:

```gdscript
var text := JSONSerializer.serialize($Level/Chests/Chest)       # { "item_id": "health_potion", "locked": true }
JSONDeserializer.deserialize_into(text, $Level/Chests/Chest)
```

```mermaid
flowchart LR
    S[Scene tree below a node] -->|NodeRecords.collect, PropertySelection| R[Record list:<br>node_path, type, script, variables]
    R -->|any serializer| F[File in any of the eight formats]
    F -->|any deserializer| R2[Record list]
    R2 -->|NodeRecords.apply| S2[Same nodes, changed variables]
```

## In the editor

Right-click a node in the Scene dock, then **Serialize As** and a format, or **Deserialize From**. These two entries replace **Create Node Table** and **Apply Node Table** of today. The dialog picks node classes and variables, keeps today's choices (include the node itself, children only or all nodes below it, a filter), shows the first rows, and remembers the choice per scene and node.

![The Serialize Nodes dialog](images/Planned-0.3.3/node-serialize-dialog.png)

**Deserialize From** writes the values to the nodes as one undo step and lists every row that found no node or had the wrong class.

## The same three nodes in every format

### JSON

A node that lacks a variable leaves the name out.

```json
[
	{
		"node_path": "Spawners/RatSpawner",
		"type": "Marker2D",
		"script": "res://level/spawner.gd",
		"position": { "x": 128.0, "y": 64.0 },
		"enemy_id": "rat",
		"count": 5,
		"interval": 2.5
	},
	{
		"node_path": "Spawners/BatSpawner",
		"type": "Marker2D",
		"script": "res://level/spawner.gd",
		"position": { "x": 640.0, "y": 96.0 },
		"enemy_id": "bat",
		"count": 2,
		"interval": 6.0
	},
	{
		"node_path": "Chests/Chest",
		"type": "Area2D",
		"script": "res://level/chest.gd",
		"position": { "x": 320.0, "y": 200.0 },
		"item_id": "health_potion",
		"locked": true
	}
]
```

### YAML

```yaml
- node_path: Spawners/RatSpawner
  type: Marker2D
  script: res://level/spawner.gd
  position:
    x: 128.0
    y: 64.0
  enemy_id: rat
  count: 5
  interval: 2.5
- node_path: Spawners/BatSpawner
  type: Marker2D
  script: res://level/spawner.gd
  position:
    x: 640.0
    y: 96.0
  enemy_id: bat
  count: 2
  interval: 6.0
- node_path: Chests/Chest
  type: Area2D
  script: res://level/chest.gd
  position:
    x: 320.0
    y: 200.0
  item_id: health_potion
  locked: true
```

### TOML

```toml
[[nodes]]
node_path = "Spawners/RatSpawner"
type = "Marker2D"
script = "res://level/spawner.gd"
enemy_id = "rat"
count = 5
interval = 2.5

[nodes.position]
x = 128.0
y = 64.0

[[nodes]]
node_path = "Spawners/BatSpawner"
type = "Marker2D"
script = "res://level/spawner.gd"
enemy_id = "bat"
count = 2
interval = 6.0

[nodes.position]
x = 640.0
y = 96.0

[[nodes]]
node_path = "Chests/Chest"
type = "Area2D"
script = "res://level/chest.gd"
item_id = "health_potion"
locked = true

[nodes.position]
x = 320.0
y = 200.0
```

### XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<nodes>
	<record node_path="Spawners/RatSpawner" type="Marker2D" script="res://level/spawner.gd" enemy_id="rat" count="5" interval="2.5">
		<position x="128.0" y="64.0"/>
	</record>
	<record node_path="Spawners/BatSpawner" type="Marker2D" script="res://level/spawner.gd" enemy_id="bat" count="2" interval="6.0">
		<position x="640.0" y="96.0"/>
	</record>
	<record node_path="Chests/Chest" type="Area2D" script="res://level/chest.gd" item_id="health_potion" locked="true">
		<position x="320.0" y="200.0"/>
	</record>
</nodes>
```

### INI

The sections are numbered; the node path is a value, because `/` in a section name means a nested object.

```ini
[0]
node_path=Spawners/RatSpawner
type=Marker2D
script=res://level/spawner.gd
position.x=128.0
position.y=64.0
enemy_id=rat
count=5
interval=2.5

[1]
node_path=Spawners/BatSpawner
type=Marker2D
script=res://level/spawner.gd
position.x=640.0
position.y=96.0
enemy_id=bat
count=2
interval=6.0

[2]
node_path=Chests/Chest
type=Area2D
script=res://level/chest.gd
position.x=320.0
position.y=200.0
item_id=health_potion
locked=true
```

### CSV

```csv
node_path,type,script,position.x,position.y,enemy_id,count,interval,item_id,locked
Spawners/RatSpawner,Marker2D,res://level/spawner.gd,128.0,64.0,rat,5,2.5,,
Spawners/BatSpawner,Marker2D,res://level/spawner.gd,640.0,96.0,bat,2,6.0,,
Chests/Chest,Area2D,res://level/chest.gd,320.0,200.0,,,,health_potion,true
```

### SQLite

```sql
CREATE TABLE "nodes" (
	"node_path" TEXT PRIMARY KEY,
	"type" TEXT,
	"script" TEXT,
	"position.x" REAL,
	"position.y" REAL,
	"enemy_id" TEXT,
	"count" INTEGER,
	"interval" REAL,
	"item_id" TEXT,
	"locked" INTEGER
);
```

| node_path | type | script | position.x | position.y | enemy_id | count | interval | item_id | locked |
|---|---|---|---|---|---|---|---|---|---|
| Spawners/RatSpawner | Marker2D | res://level/spawner.gd | 128.0 | 64.0 | rat | 5 | 2.5 | NULL | NULL |
| Spawners/BatSpawner | Marker2D | res://level/spawner.gd | 640.0 | 96.0 | bat | 2 | 6.0 | NULL | NULL |
| Chests/Chest | Area2D | res://level/chest.gd | 320.0 | 200.0 | NULL | NULL | NULL | health_potion | 1 |

### Binary layout

Every record has every field; a field the node lacks holds zero bytes. Reading back never writes a variable a node does not have, so the zero is harmless.

| Field | Stored as | Bytes |
|---|---|---|
| `node_path` | text (UTF-8) | 64 |
| `type` | text (UTF-8) | 24 |
| `script` | text (UTF-8) | 64 |
| `position.x` | `float32` | 4 |
| `position.y` | `float32` | 4 |
| `enemy_id` | text (UTF-8) | 24 |
| `count` | `int64` | 8 |
| `interval` | `float64` | 8 |
| `item_id` | text (UTF-8) | 24 |
| `locked` | `uint8` | 1 |
| | **one record** | **225** |

3 records are a file of 675 bytes.

## One node alone

```json
{ "item_id": "health_potion", "locked": true }
```

```ini
item_id=health_potion
locked=true
```

## Requirements

| ID | Requirement |
|---|---|
| T5-1 | The scene of this page with the selection shown, written with `serialize_to_file()` to `nodes.<ending>` with default options (SQLite: key `node_path`; binary: the layout shown), gives byte for byte the content shown on this page: one record per node, in tree order. |
| T5-2 | Every record of a node tree starts with `node_path`, `type`, `script`, in this order. `node_path` is relative to the serialized node. |
| T5-3 | Reading back changes only the chosen variables of nodes that exist; it never adds, removes, renames or moves a node and never changes a script. |
| T5-4 | A row without a matching node, or with a different `type`, is skipped and reported; the other rows are applied. |
| T5-5 | A variable that points to a node is written as its node path, a variable that points to a scene or another resource as its file path. |
| T5-6 | One node alone serializes as one record without the three fixed values and reads back with `deserialize_into()`. |
| T5-7 | In the editor the dialog offers classes and variables found below the node, previews at least 10 rows, and applies a file as one undo step. |
| T5-8 | `NodeRecords` compiles with every format module switched off; no format module includes its header. |
| T5-9 | **Create Node Table** and **Apply Node Table** no longer exist in the Scene dock; a node table file written by 0.3.2 as CSV is applied by **Deserialize From** without a change. |

- Concepts: [#826](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/826), menu [#821](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/821); the node table of today: [#469](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/469), [#615](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/615)
