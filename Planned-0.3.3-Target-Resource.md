# Planned 0.3.3, target 4: One resource

*Part of [Planned: Version 0.3.3](Planned-Version-0.3.3). Rules: [Values and rules](Planned-0.3.3-Values-And-Rules). Other targets: [array of records](Planned-0.3.3-Target-Array-Of-Records) · [array of nested objects](Planned-0.3.3-Target-Array-Of-Nested-Objects) · [dictionary](Planned-0.3.3-Target-Dictionary) · [node](Planned-0.3.3-Target-Node).*

<!-- toc -->
**Contents**

1\. [The goal](#the-goal)<br>
2\. [The class](#the-class)<br>
3\. [In code](#in-code)<br>
4\. [In the editor](#in-the-editor)<br>
5\. [The same profile in every format](#the-same-profile-in-every-format)<br>
&emsp;5.1\. [JSON](#json)<br>
&emsp;5.2\. [YAML](#yaml)<br>
&emsp;5.3\. [TOML](#toml)<br>
&emsp;5.4\. [XML](#xml)<br>
&emsp;5.5\. [INI](#ini)<br>
&emsp;5.6\. [CSV](#csv)<br>
&emsp;5.7\. [SQLite](#sqlite)<br>
&emsp;5.8\. [Binary layout](#binary-layout)<br>
6\. [Resources inside a resource](#resources-inside-a-resource)<br>
7\. [Requirements](#requirements)
<!-- /toc -->

## The goal

One resource is written as one record in every format, and a file fills a resource of the class I name. This is the settings file, the player profile, the save slot.

This does not replace `.tres` and `.res`. Godot's own formats store the class and every sub-resource and stay the way to save a resource as a resource. A data file holds the values only: readable, editable outside of Godot, and loadable into any class with fitting variables.

| | `.tres` / `.res` | Data file of 0.3.3 |
|---|---|---|
| Knows its class | yes | no, the caller names it |
| Loaded with | `load()`, `ResourceLoader` | `JSONDeserializer.deserialize_from_file(path, PlayerProfile)` |
| Edited outside of Godot | hard | yes |
| Use it for | assets of the project | data: settings, tables, saves, content from other tools |

## The class

```gdscript
class_name PlayerProfile
extends Resource

@export var player_name: String
@export var level: int = 1
@export var play_time: float
@export var hardcore: bool
@export var favorite_color: Color = Color.WHITE
@export var last_position: Vector2
@export var unlocked: PackedStringArray
@export var portrait: Texture2D
```

```csharp
[GlobalClass]
public partial class PlayerProfile : Resource
{
	[Export] public string PlayerName { get; set; }
	[Export] public int Level { get; set; } = 1;
	[Export] public float PlayTime { get; set; }
	[Export] public bool Hardcore { get; set; }
	[Export] public Color FavoriteColor { get; set; } = Colors.White;
	[Export] public Vector2 LastPosition { get; set; }
	[Export] public string[] Unlocked { get; set; }
	[Export] public Texture2D Portrait { get; set; }
}
```

## In code

A new object from a file, or values into an object that already exists:

```gdscript
var text := TOMLSerializer.serialize(profile)
var loaded: PlayerProfile = TOMLDeserializer.deserialize(text, PlayerProfile)   # a new PlayerProfile

TOMLDeserializer.deserialize_into(text, profile)                                # fills the one I have

var result := TOMLDeserializer.try_deserialize(text, PlayerProfile)
if not result.is_ok():
	print(result.get_error_message(), " at line ", result.get_error_line())
```

```csharp
string text = TomlSerializer.Serialize(profile);
PlayerProfile loaded = TomlDeserializer.Deserialize<PlayerProfile>(text);
TomlDeserializer.DeserializeInto(text, profile);
if (TomlDeserializer.TryDeserialize(text, out PlayerProfile checkedProfile, out DataResult result))
{
	GD.Print(checkedProfile.PlayerName);
}
```

```mermaid
sequenceDiagram
    participant G as Game code
    participant D as TOMLDeserializer
    participant R as TOMLReader
    participant M as DataMapper
    G->>D: try_deserialize(text, PlayerProfile)
    D->>R: read(text)
    R-->>D: plain values, or error with line and column
    D->>M: from_values(values, PlayerProfile)
    M-->>D: PlayerProfile, warnings
    D-->>G: result: value, error, warnings
```

## In the editor

A resource has the same entries as an array. They sit in the resource menu at the top of the Inspector dock, and in the right-click menu of the resource file in the FileSystem dock: **Serialize As** and a format, **Deserialize From**, **Save In SQLite Database** (one row). Deserializing into an open resource changes its variables as one undo step and reports what did not fit.

![Serialize As on a resource, and the report after Deserialize From](images/Planned-0.3.3/resource-menu.png)

## The same profile in every format

### JSON

```json
{
	"player_name": "Ada",
	"level": 12,
	"play_time": 5321.5,
	"hardcore": false,
	"favorite_color": "#3d6fc4ff",
	"last_position": { "x": 412.0, "y": -96.5 },
	"unlocked": ["double_jump", "dash"],
	"portrait": "res://portraits/ada.png"
}
```

### YAML

```yaml
player_name: Ada
level: 12
play_time: 5321.5
hardcore: false
favorite_color: "#3d6fc4ff"
last_position:
  x: 412.0
  y: -96.5
unlocked:
  - double_jump
  - dash
portrait: res://portraits/ada.png
```

### TOML

```toml
player_name = "Ada"
level = 12
play_time = 5321.5
hardcore = false
favorite_color = "#3d6fc4ff"
unlocked = ["double_jump", "dash"]
portrait = "res://portraits/ada.png"

[last_position]
x = 412.0
y = -96.5
```

### XML

One record alone is the top element.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<record player_name="Ada" level="12" play_time="5321.5" hardcore="false" favorite_color="#3d6fc4ff" unlocked="double_jump,dash" portrait="res://portraits/ada.png">
	<last_position x="412.0" y="-96.5"/>
</record>
```

### INI

One record alone has no section: its variables are keys at the top of the file. A nested object would be a section (`[reward]`). In a list, each record is a numbered section.

```ini
player_name=Ada
level=12
play_time=5321.5
hardcore=false
favorite_color=#3d6fc4ff
last_position.x=412.0
last_position.y=-96.5
unlocked=double_jump,dash
portrait=res://portraits/ada.png
```

### CSV

The column names and one row.

```csv
player_name,level,play_time,hardcore,favorite_color,last_position.x,last_position.y,unlocked,portrait
Ada,12,5321.5,false,#3d6fc4ff,412.0,-96.5,"double_jump,dash",res://portraits/ada.png
```

### SQLite

A table with one row. Saving several profiles into the same table gives one row each.

```sql
CREATE TABLE "profile" (
	"player_name" TEXT,
	"level" INTEGER,
	"play_time" REAL,
	"hardcore" INTEGER,
	"favorite_color" TEXT,
	"last_position.x" REAL,
	"last_position.y" REAL,
	"unlocked" TEXT,
	"portrait" TEXT
);
```

| player_name | level | play_time | hardcore | favorite_color | last_position.x | last_position.y | unlocked | portrait |
|---|---|---|---|---|---|---|---|---|
| Ada | 12 | 5321.5 | 0 | #3d6fc4ff | 412.0 | -96.5 | double_jump,dash | res://portraits/ada.png |

### Binary layout

| Field | Stored as | Bytes |
|---|---|---|
| `player_name` | text (UTF-8) | 32 |
| `level` | `int64` | 8 |
| `play_time` | `float64` | 8 |
| `hardcore` | `uint8` | 1 |
| `favorite_color` | 4 x `uint8` (red, green, blue, alpha) | 4 |
| `last_position.x` | `float32` | 4 |
| `last_position.y` | `float32` | 4 |
| `unlocked` | text (UTF-8) | 64 |
| `portrait` | text (UTF-8) | 64 |
| | **one record** | **189** |

1 record is a file of 189 bytes.

## Resources inside a resource

- A resource with a file (`portrait`) is written as its path and loaded from that path when read.
- A resource without a file (built into the outer one) is one object inside: nested in a format that nests, spread into columns in a flat format. See [target 2](Planned-0.3.3-Target-Array-Of-Nested-Objects).
- A list of resources inside follows target 2 as well.

## Requirements

| ID | Requirement |
|---|---|
| T4-1 | The profile of this page, written with `serialize_to_file()` to `profile.<ending>` with default options (binary: the layout shown), gives byte for byte the content shown on this page. |
| T4-2 | `deserialize(text, PlayerProfile)` gives a new object whose eight variables are `==` to the original. `deserialize_into(text, profile)` with a file that names three variables changes these three and leaves the other five as they were. |
| T4-3 | The four variables every resource has (`resource_name`, `resource_path`, `resource_local_to_scene`, `script`) are never written. |
| T4-4 | A resource with a file is written as its `res://` or `user://` path, never as its content. |
| T4-5 | `try_deserialize()` returns value, error (message, line, column, variable) and warnings; it prints nothing. |
| T4-6 | `load("profile.json")` returns the `JSON` resource of the file, never a `PlayerProfile`. Loading `.tres` and `.res` files passes the existing engine tests unchanged. |
| T4-7 | In the editor **Deserialize From** on an open resource is one undo step and lists every warning. |

- Concepts: [#811](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/811), [#826](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/826), menu [#821](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/821)
