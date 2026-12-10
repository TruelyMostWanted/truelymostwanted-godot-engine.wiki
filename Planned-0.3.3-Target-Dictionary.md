# Planned 0.3.3, target 3: Dictionary

*Part of [Planned: Version 0.3.3](Planned-Version-0.3.3). Rules: [Values and rules](Planned-0.3.3-Values-And-Rules). Other targets: [array of records](Planned-0.3.3-Target-Array-Of-Records) · [array of nested objects](Planned-0.3.3-Target-Array-Of-Nested-Objects) · [resource](Planned-0.3.3-Target-Resource) · [node](Planned-0.3.3-Target-Node).*

<!-- toc -->
**Contents**

1\. [The goal](#the-goal)<br>
2\. [Dictionary of simple values](#dictionary-of-simple-values)<br>
&emsp;2.1\. [JSON](#json)<br>
&emsp;2.2\. [YAML](#yaml)<br>
&emsp;2.3\. [TOML](#toml)<br>
&emsp;2.4\. [INI](#ini)<br>
&emsp;2.5\. [XML](#xml)<br>
&emsp;2.6\. [CSV](#csv)<br>
&emsp;2.7\. [SQLite](#sqlite)<br>
&emsp;2.8\. [Binary layout](#binary-layout)<br>
3\. [Dictionary of objects](#dictionary-of-objects)<br>
&emsp;3.1\. [JSON](#json-1)<br>
&emsp;3.2\. [YAML](#yaml-1)<br>
&emsp;3.3\. [TOML](#toml-1)<br>
&emsp;3.4\. [INI](#ini-1)<br>
&emsp;3.5\. [XML](#xml-1)<br>
&emsp;3.6\. [CSV](#csv-1)<br>
&emsp;3.7\. [SQLite](#sqlite-1)<br>
&emsp;3.8\. [Binary layout](#binary-layout-1)<br>
4\. [Keys](#keys)<br>
5\. [In the editor](#in-the-editor)<br>
6\. [Requirements](#requirements)
<!-- /toc -->

## The goal

A dictionary, untyped or typed (`Dictionary[K, V]`), is written in every format and comes back with the same keys, values and order. What it looks like depends on the declared type of its values; an untyped dictionary is judged by the values it holds:

```mermaid
flowchart TD
    D[Dictionary] --> Q{What are the values?}
    Q -->|simple values| A[Key/value list<br>prices: name to number]
    Q -->|objects or dictionaries| B[Keyed record list<br>enemies: name to EnemyStats]
    Q -->|mixed, or lists of objects| C[One record with nested values<br>same rules as a resource]
```

## Dictionary of simple values

```gdscript
@export var prices: Dictionary[StringName, int] = {
	&"iron_sword": 120,
	&"health_potion": 25,
	&"iron_ore": 8,
}
```

```csharp
[Export] public Godot.Collections.Dictionary<StringName, int> Prices { get; set; }
```

```gdscript
var text := JSONSerializer.serialize(prices)
var back: Dictionary[StringName, int] = {}
JSONDeserializer.deserialize_into(text, back)        # the typed dictionary carries key type and value type
```

```csharp
string text = JsonSerializer.Serialize(Prices);
var back = JsonDeserializer.Deserialize<Godot.Collections.Dictionary<StringName, int>>(text);
```

In a format that nests, the keys are the names. In a flat format every entry is a row with `key` and `value`.

### JSON

```json
{ "iron_sword": 120, "health_potion": 25, "iron_ore": 8 }
```

### YAML

```yaml
iron_sword: 120
health_potion: 25
iron_ore: 8
```

### TOML

```toml
iron_sword = 120
health_potion = 25
iron_ore = 8
```

### INI

```ini
iron_sword=120
health_potion=25
iron_ore=8
```

### XML

A key is data and not always a valid element name, so XML always writes it as the `key` attribute.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<prices>
	<record key="iron_sword" value="120"/>
	<record key="health_potion" value="25"/>
	<record key="iron_ore" value="8"/>
</prices>
```

### CSV

```csv
key,value
iron_sword,120
health_potion,25
iron_ore,8
```

### SQLite

```sql
CREATE TABLE "prices" (
	"key" TEXT PRIMARY KEY,
	"value" INTEGER
);
```

| key | value |
|---|---|
| iron_sword | 120 |
| health_potion | 25 |
| iron_ore | 8 |

### Binary layout

| Field | Stored as | Bytes |
|---|---|---|
| `key` | text (UTF-8) | 24 |
| `value` | `int64` | 8 |
| | **one record** | **32** |

3 records are a file of 96 bytes.

## Dictionary of objects

```gdscript
class_name EnemyStats
extends Resource

@export var health: int
@export var speed: float
@export var flying: bool
@export var weak_to: PackedStringArray
```

```gdscript
@export var enemies: Dictionary[StringName, EnemyStats]
```

```csharp
[GlobalClass]
public partial class EnemyStats : Resource
{
	[Export] public int Health { get; set; }
	[Export] public float Speed { get; set; }
	[Export] public bool Flying { get; set; }
	[Export] public string[] WeakTo { get; set; }
}
```

```gdscript
var text := INISerializer.serialize(enemies)
var back: Dictionary[StringName, EnemyStats] = {}
INIDeserializer.deserialize_into(text, back)
```

```csharp
string text = IniSerializer.Serialize(Enemies);
var back = IniDeserializer.Deserialize<Godot.Collections.Dictionary<StringName, EnemyStats>>(text);
```

In a format that nests, every record is named by its key. In a flat format the table gets `key` as its first column.

### JSON

```json
{
	"slime": {
		"health": 20,
		"speed": 40.0,
		"flying": false,
		"weak_to": ["fire"]
	},
	"bat": {
		"health": 12,
		"speed": 160.0,
		"flying": true,
		"weak_to": ["fire", "light"]
	}
}
```

### YAML

```yaml
slime:
  health: 20
  speed: 40.0
  flying: false
  weak_to:
    - fire
bat:
  health: 12
  speed: 160.0
  flying: true
  weak_to:
    - fire
    - light
```

### TOML

```toml
[slime]
health = 20
speed = 40.0
flying = false
weak_to = ["fire"]

[bat]
health = 12
speed = 160.0
flying = true
weak_to = ["fire", "light"]
```

### INI

```ini
[slime]
health=20
speed=40.0
flying=false
weak_to=fire

[bat]
health=12
speed=160.0
flying=true
weak_to=fire,light
```

### XML

```xml
<?xml version="1.0" encoding="UTF-8"?>
<enemies>
	<record key="slime" health="20" speed="40.0" flying="false" weak_to="fire"/>
	<record key="bat" health="12" speed="160.0" flying="true" weak_to="fire,light"/>
</enemies>
```

### CSV

```csv
key,health,speed,flying,weak_to
slime,20,40.0,false,fire
bat,12,160.0,true,"fire,light"
```

### SQLite

The `key` column is the primary key. Lists of objects inside the values would be inner tables whose `parent` holds the key.

```sql
CREATE TABLE "enemies" (
	"key" TEXT PRIMARY KEY,
	"health" INTEGER,
	"speed" REAL,
	"flying" INTEGER,
	"weak_to" TEXT
);
```

| key | health | speed | flying | weak_to |
|---|---|---|---|---|
| slime | 20 | 40.0 | 0 | fire |
| bat | 12 | 160.0 | 1 | fire,light |

### Binary layout

| Field | Stored as | Bytes |
|---|---|---|
| `key` | text (UTF-8) | 24 |
| `health` | `int64` | 8 |
| `speed` | `float64` | 8 |
| `flying` | `uint8` | 1 |
| `weak_to` | text (UTF-8) | 32 |
| | **one record** | **73** |

2 records are a file of 146 bytes.

## Keys

- A key is data: it is written as it is, never changed to snake_case.
- A key that is not text (`int`, `Vector2i`) is written by the rules for values: `3`, `1 3`. It is read back by the key type of the dictionary; an untyped dictionary reads keys as text.
- Where a key is used as a name (INI section, column of a spread dictionary), `.` is written `\.`, `/` is written `\/` and `\` is written `\\`. TOML quotes keys it cannot write bare; XML always writes the key as an attribute.
- Two keys that give the same text stop the call with an error that names both.
- The order of the entries in the file is the order of the dictionary.

## In the editor

Right-click the dictionary in the Inspector: the same **Serialize As**, **Deserialize From** and **Save In SQLite Database** entries as for an array. With the **DataLayout** checkbox of the dialog, a `DataLayout` file is written next to the data. A dictionary of objects shows as one table in the Tables dock, with the key as the row header.

## Requirements

| ID | Requirement |
|---|---|
| T3-1 | The two dictionaries of this page, written with `serialize_to_file()` to `prices.<ending>` and `enemies.<ending>` with default options, give byte for byte the content shown on this page. |
| T3-2 | `deserialize_from_file_into()` of each result into an empty typed dictionary gives a dictionary for which `==` with the original is true, with the entries in the same order. |
| T3-3 | The calls and the Inspector menu accept an untyped `Dictionary` and a typed `Dictionary[K, V]`. An untyped dictionary with the content of this page gives the same files as the typed one. |
| T3-4 | In a flat format a dictionary always has a first column named `key`; a dictionary of simple values has exactly the columns `key` and `value`. |
| T3-5 | A dictionary with mixed values is written as one record by the rules of [target 4](Planned-0.3.3-Target-Resource); lists of objects inside it follow [target 2](Planned-0.3.3-Target-Array-Of-Nested-Objects) with the key as `parent`. |
| T3-6 | Two keys that give the same text in the file stop the call with an error that names both keys. A dictionary with the keys `a.b`, `a/b` and `a\b` reads back equal in every format. |

- Concepts: [#826](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/826), menu [#821](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/821)
