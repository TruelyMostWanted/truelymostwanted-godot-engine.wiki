# YAML

YAML is the format for nested data that people write by hand: enemy lists, dialogue, configuration with lists inside lists. A `.yaml` or `.yml` file in your project loads as a `YAML` resource. The format comes from the `yaml` module, which is part of every build unless it is turned off. For the other text formats, see [Text Serialization](Text-Serialization).

To follow along, open the folder [`yaml`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/yaml) of the test project: `resources/enemies.yaml` is the file of this page, and `scenes/example_gd.tscn` runs the snippets below.

<!-- toc -->
**Contents**

1\. [In the editor](#in-the-editor)<br>
2\. [The data](#the-data)<br>
3\. [The file](#the-file)<br>
4\. [Using the API](#using-the-api)<br>
5\. [Enemy stats from the file](#enemy-stats-from-the-file)<br>
6\. [Save your own resource as YAML](#save-your-own-resource-as-yaml)<br>
7\. [Further](#further)
<!-- /toc -->

## In the editor

Double-click `enemies.yaml` in the FileSystem dock: it opens in the script editor with YAML highlighting for keys (also after `- `), strings, comments, `true`, `false` and `null`.

![enemies.yaml in the script editor: a comment, an enemies list with Slime and Bat, and boss set to null](images/YAML/text-yaml.png)

Select the file once instead, and the Inspector shows the summary `YAML: Dictionary, 2 keys`, the parse status and a tree with the columns Key, Type and Value. Values are typed by the YAML 1.2 core schema, as the Type column shows: `hp: 12` is an `int`, `speed: 1.5` a `float`, `flying: true` a `bool`. More in [Data File Inspector](Data-File-Inspector).

![Inspector of enemies.yaml: summary YAML: Dictionary, 2 keys, and a tree with enemies opened to Slime with hp int 12, speed float 1.5 and drops Array, and boss null](images/YAML/insp-yaml.png)

Parse errors are checked while you type. YAML does not allow tabs in indentation, so the editor always indents `.yaml`/`.yml` files with spaces (size from **Text Editor > Behavior > Indent > Size**), whatever **Indent Type** says; **Convert Indent on Save** keeps them as spaces too.

![A YAML file with a tab on line 7, marked as an error](images/YAML/data-file-yaml.png)

## The data

`YAML` is a [TextDataFormat](Class-TextDataFormat) resource. `data` is a tree of `Dictionary` (mappings, keys in the order of the file), `Array` (sequences), `String`, `int`, `float`, `bool` and `null`. `yes` and `on` are strings, as in YAML 1.2; quoted values and keys are always strings.

On top of `data`, `YAML` addresses values by a path of keys and indices separated by `/`: `get_value("enemies/0/hp")`, `set_value()`, `has_value()`, `erase_value()`. `set_value()` with an index equal to the size of a sequence appends. A file can hold several documents separated by `---`: `data` is the first, and `get_document_count()`, `get_document()`, `add_document()` and `remove_document()` reach all of them. In C#, the class is called `Yaml`.

## The file

The `enemies.yaml` of this page:

```yaml
# Enemy definitions
enemies:
  - name: Slime
    hp: 12
    speed: 1.5
    drops: [gel]
  - name: Bat
    hp: 6
    speed: 4.0
    flying: true
boss: null
```

When `YAML` writes data, mappings and sequences are block style, indented by [SerializerOptions](Class-SerializerOptions) `indent` (spaces); arrays of only numbers, booleans and `null` stay on one line (`[1.5, 2.0]`), strings get quotes only where needed, and strings with line breaks become `|` blocks.

## Using the API

**GDScript**
```gdscript
var enemies := load("res://yaml/resources/enemies.yaml") as YAML
print(enemies.get_value("enemies/0/name")) # Prints Slime
print(enemies.get_value("enemies/1/flying", false)) # Prints true

var mine := YAML.new()
mine.parse(enemies.encode_to_text()) # A copy, not the cached resource.
mine.set_value("enemies/2", { "name": "Ghost", "hp": 20 }) # Index 2 == size: appends.
mine.save("user://enemies.yaml")
```

**C#**
```csharp
var enemies = GD.Load<Yaml>("res://yaml/resources/enemies.yaml");
GD.Print(enemies.GetValue("enemies/0/name")); // Prints Slime
GD.Print(enemies.GetValue("enemies/1/flying", false)); // Prints True

var mine = new Yaml();
mine.Parse(enemies.EncodeToText()); // A copy, not the cached resource.
mine.SetValue("enemies/2", new Godot.Collections.Dictionary { { "name", "Ghost" }, { "hp", 20 } });
mine.Save("user://enemies.yaml");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/yaml.hpp>

Ref<YAML> enemies = ResourceLoader::get_singleton()->load("res://yaml/resources/enemies.yaml");
UtilityFunctions::print(enemies->get_value("enemies/0/name")); // Prints Slime

Ref<YAML> mine;
mine.instantiate();
mine->parse(enemies->encode_to_text()); // A copy, not the cached resource.
Dictionary ghost;
ghost["name"] = "Ghost";
ghost["hp"] = 20;
mine->set_value("enemies/2", ghost); // Index 2 == size: appends.
mine->save("user://enemies.yaml");
```

Inside a key, `~` is written `~0` and `/` is written `~1`, as in JSON Pointer. After a failed `parse()`, `get_error_line()`, `get_error_column()` and `get_error_message()` say what is wrong (`Tabs can't be used for indentation.`).

## Enemy stats from the file

Each enemy scene asks the file for its stats by name, so a designer balances the game in one place.

**GDScript**
```gdscript
class_name Enemy extends CharacterBody2D

const STATS: YAML = preload("res://yaml/resources/enemies.yaml")
@export var enemy_name := "Slime"
var hp := 0
var speed := 0.0

func _ready() -> void:
	for stats in STATS.data["enemies"]:
		if stats["name"] == enemy_name:
			hp = stats["hp"]
			speed = stats["speed"]
			return
	push_error("No stats for %s in enemies.yaml" % enemy_name)
```

**C#**
```csharp
using Godot;

public partial class Enemy : CharacterBody2D
{
    private static readonly Yaml Stats = GD.Load<Yaml>("res://yaml/resources/enemies.yaml");
    [Export] public string EnemyName { get; set; } = "Slime";
    public int Hp { get; private set; }
    public float Speed { get; private set; }

    public override void _Ready()
    {
        foreach (var entry in Stats.Data.AsGodotDictionary()["enemies"].AsGodotArray())
        {
            var stats = entry.AsGodotDictionary();
            if ((string)stats["name"] == EnemyName)
            {
                Hp = (int)stats["hp"];
                Speed = (float)stats["speed"];
                return;
            }
        }
        GD.PushError($"No stats for {EnemyName} in enemies.yaml");
    }
}
```

**C++ (GDExtension)**
```cpp
void Enemy::_ready() {
	Ref<YAML> stats_file = ResourceLoader::get_singleton()->load("res://yaml/resources/enemies.yaml");
	Array list = Dictionary(stats_file->get_data())["enemies"];
	for (int i = 0; i < list.size(); i++) {
		Dictionary stats = list[i];
		if (String(stats["name"]) == enemy_name) {
			hp = stats["hp"];
			speed = stats["speed"];
			return;
		}
	}
	UtilityFunctions::push_error("No stats for ", enemy_name, " in enemies.yaml");
}
```

`load()` and `preload()` cache the file, so all enemies share one parsed copy. A [data schema](Data-Schemas#validate-yaml-and-toml) catches a missing `hp` or a typo before the game runs.

## Save your own resource as YAML

Any `Resource` can be saved as YAML, with `$type` and `$format_version` keys first; nested resources are nested mappings, arrays of resources are sequences of mappings. Such a file loads back as your class, not as `YAML`.

**GDScript**
```gdscript
ResourceSaver.save(settings, "user://settings.yaml") # settings is a GameSettings (class_name GameSettings extends Resource)
var loaded := load("user://settings.yaml") as GameSettings
var text := YAML.serialize(settings)
```

**C#**
```csharp
ResourceSaver.Save(settings, "user://settings.yaml");
var loaded = GD.Load<GameSettings>("user://settings.yaml");
string text = Yaml.Serialize(settings);
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(settings, "user://settings.yaml");
Ref<GameSettings> loaded = ResourceLoader::get_singleton()->load("user://settings.yaml");
String text = YAML::serialize(settings);
```

`user://settings.yaml` for a `GameSettings` with an enum `quality`, a `Vector2i` `resolution`, a nested `audio` resource and an `Array[PlayerProfile]` named `profiles`:

```yaml
$type: GameSettings
$format_version: 1
title: Space Trader
quality: High
resolution: [1920, 1080]
fullscreen: true
audio:
  master_volume: 1.0
  music_volume: 0.5
  muted: false
profiles:
  - name: Ann
    level: 12
```

A hand-written file needs only what differs from the defaults. Without `$type`, it loads as `YAML`; name the class to get yours: `ResourceLoader.load("res://config/low.yaml", "GameSettings")`.

## Further

- **Limits:** anchors and aliases, merge keys (`<<`), tags other than `!!str`, `!!int`, `!!float`, `!!bool`, `!!null`, complex keys (`?`), tabs in indentation and nesting deeper than 256 levels stop the parsing with an error. `parse_string()`, `stringify()`, `serialize()` and `deserialize()` use the first document only. Comments survive a save only while `data` is unchanged and the text was kept (the editor keeps it, exported games don't).
- **Platforms:** all, including the Web export: pure parsing code, no threads. `res://` is read-only in exported games; save to `user://` (IndexedDB on the Web). A build with `module_yaml_enabled=no` has no `YAML` class, no `.yaml` loader and no YAML highlighter; check `ClassDB.class_exists("YAML")` in code that must run without it.
- **Related:** [JSON](JSON) (the same tree, for web services), [TOML](TOML), [Data Schemas](Data-Schemas), [Text Serialization](Text-Serialization).
- Class reference: [YAML](Class-YAML), [TextDataFormat](Class-TextDataFormat), [SerializerOptions](Class-SerializerOptions).
- Test project: [`yaml`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/yaml)

Issues: #155, #268, #278
