# Text serialization: JSON, INI, CSV and XML

Any `Resource` can be saved and loaded as **JSON**, **INI**, **CSV** or **XML** (and [TOML](TOML) with the TOML module), based on its stored properties (`PROPERTY_USAGE_STORAGE`). `ResourceSaver` and `ResourceLoader` pick the format from the file extension. `ResourceTextSerializer` does the same with strings, with one `serialize()`/`deserialize()` for every format.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Reference](#reference)<br>
3\. [Tables as CSV](#tables-as-csv)<br>
4\. [XML example](#xml-example)<br>
5\. [One call per format](#one-call-per-format)<br>
6\. [Adding a format (C++ modules)](#adding-a-format-c-modules)<br>
7\. [Platforms](#platforms)<br>
8\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

**GDScript**
```gdscript
var settings := AudioSettings.new() # class_name AudioSettings extends Resource
settings.master_volume = 0.8
ResourceSaver.save(settings, "user://audio.json") # also .ini, .xml, .toml
var loaded := ResourceLoader.load("user://audio.json") as AudioSettings

var text := ResourceTextSerializer.serialize(settings, &"json")
var copy := ResourceTextSerializer.deserialize(text, &"json")
```

**C#**
```csharp
var settings = new AudioSettings(); // [GlobalClass] Resource
settings.MasterVolume = 0.8f;
ResourceSaver.Save(settings, "user://audio.json");
var loaded = ResourceLoader.Load<AudioSettings>("user://audio.json");

string text = ResourceTextSerializer.Serialize(settings, "json");
Resource copy = ResourceTextSerializer.Deserialize(text, "json");
```

**C++ (GDExtension)**
```cpp
Ref<AudioSettings> settings;
settings.instantiate();
ResourceSaver::get_singleton()->save(settings, "user://audio.json");
Ref<AudioSettings> loaded = ResourceLoader::get_singleton()->load("user://audio.json");

String text = ResourceTextSerializer::get_singleton()->serialize(settings, "json");
Ref<Resource> copy = ResourceTextSerializer::get_singleton()->deserialize(text, "json");
```

In C#, the stored property names are the C# names (`OwnerName`, `MainHand`), so files contain `<OwnerName>` and enum values like `Common`. The examples below use the GDScript names.

## Reference

| Format | Extension | Format name | Type marker | Notes |
|---|---|---|---|---|
| JSON | `.json` | `&"json"` | `"$type"` | A plain `.json` file without the marker still loads as a `JSON` resource. |
| INI | `.ini` | `&"ini"` | `$type` | Option `plain` writes values other tools can read. |
| CSV | `.csv` | `&"csv"` | none | One typed array of flat records; load with a type hint. Check with `can_save_as_csv()`. |
| XML | `.xml` | `&"xml"` | `<resource type="…">` | Other XML files are left to other loaders. |
| TOML | `.toml` | `&"toml"` | `"$type"` | See [TOML](TOML). |

`get_formats()` lists the registered formats, `has_format(name)` checks one. `serialize()` returns exactly the text `ResourceSaver` writes into a file with that extension. Missing options come from the project settings `filesystem/resources/text_formats/` (`json_indent`, `enums_as_names`, `ini_plain_values`, `csv_delimiter`).

| Option | Formats | Meaning |
|---|---|---|
| `"indent"` | JSON, XML | indentation; `""` writes one line |
| `"enums_as_names"` | all | enums as names or numbers |
| `"plain"` | INI | values without type syntax |
| `"delimiter"` | CSV | one character; also for `deserialize()` |
| `"defaults"` | JSON, INI | root values equal to this resource are not written |

Method names (the same verbs in every class):

| Level | Converts | Methods | Classes |
|---|---|---|---|
| Data | `Variant`/`Dictionary`/`Array` <-> text | `parse(text) -> Error`, `parse_string(text) -> Variant` (static), `stringify(data, ...) -> String` (static) | `JSON`, `TOML` |
| Resource | `Resource` <-> text | `serialize(resource, options = {}) -> String`, `deserialize(text, type_hint = "") -> Resource` | `ResourceTextSerializer` (with a `format` argument), `TOML` |

`resource_to_dictionary()` and `dictionary_to_resource()` work on the tree, not on text.

## Tables as CSV

CSV fits a resource with one typed array of flat records (each record: only simple values). A CSV file has no type marker: load it with a type hint.

**GDScript**
```gdscript
var list := BusList.new() # @export var entries: Array[AudioBus]
if ResourceTextSerializer.can_save_as_csv(list):
	ResourceSaver.save(list, "user://buses.csv")
var loaded := ResourceLoader.load("user://buses.csv", "BusList") as BusList
```

**C#**
```csharp
if (ResourceTextSerializer.CanSaveAsCsv(list))
    ResourceSaver.Save(list, "user://buses.csv");
var loaded = ResourceLoader.Load<BusList>("user://buses.csv", "BusList");
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(list, "user://buses.csv");
Ref<Resource> loaded = ResourceLoader::get_singleton()->load("user://buses.csv", "BusList");
```

## XML example

Resources used below (GDScript):

```gdscript
class_name Item
extends Resource
enum Rarity { COMMON, RARE, EPIC = 5 }
@export var name: String = ""
@export var count: int = 1
@export var weight: float = 1.0
@export var rarity: Rarity = Rarity.COMMON
@export var offset: Vector2 = Vector2.ZERO
@export var code: String = ""
```
```gdscript
class_name Inventory
extends Resource
@export var owner_name: String = ""
@export var gold: int = 0
@export var tint: Color = Color.WHITE
@export var main_hand: Item
@export var items: Array[Item] = []
@export var scores: Dictionary[String, int] = {}
@export var notes: Dictionary = {}
@export var anything: Variant
```

```gdscript
var sword := Item.new()
sword.name = "Sword"
sword.weight = 0.5
sword.rarity = Item.Rarity.EPIC
sword.offset = Vector2(0.5, -2.0)
sword.code = "007"
var potion := Item.new()
potion.name = "Potion"
potion.count = 3
potion.weight = 0.5
var inv := Inventory.new()
inv.owner_name = "Ada"
inv.gold = 250
inv.tint = Color.RED
inv.main_hand = sword
inv.items = [potion]
inv.scores = { "ann": 10, "my key": 20 }
inv.notes = { "lives": 3, "ratio": 1.0 }
inv.anything = [1, "3", null]
ResourceSaver.save(inv, "user://inventory.xml")
var loaded := ResourceLoader.load("user://inventory.xml") as Inventory
print(loaded.main_hand.name) # Prints Sword
```

The file `user://inventory.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<resource type="Inventory" format_version="1">
  <owner_name>Ada</owner_name>
  <gold>250</gold>
  <tint>#ff0000ff</tint>
  <main_hand>
    <name>Sword</name>
    <count>1</count>
    <weight>0.5</weight>
    <rarity>Epic</rarity>
    <offset kind="array">0.5, -2.0</offset>
    <code kind="string">007</code>
  </main_hand>
  <items kind="array">
    <item>
      <name>Potion</name>
      <count>3</count>
      <weight>0.5</weight>
      <rarity>Common</rarity>
      <offset kind="array">0.0, 0.0</offset>
      <code/>
    </item>
  </items>
  <scores>
    <ann>10</ann>
    <entry key="my key">20</entry>
  </scores>
  <notes>
    <lives>3</lives>
    <ratio>1.0</ratio>
  </notes>
  <anything kind="array">
    <item>1</item>
    <item kind="string">3</item>
    <item kind="null"/>
  </anything>
</resource>
```

With a type hint, `ResourceLoader.load(path, "Inventory")` reads any root element as that type.

| Value | XML |
|---|---|
| `String` | `<name>Sword</name>`; text that reads as a number or boolean gets `kind="string"`; an empty string is `<code/>`; whitespace only is CDATA |
| `int`, `float`, `bool` | `<gold>250</gold>`, `<ratio>1.0</ratio>` (a float always has a `.`), `<flag>true</flag>` |
| enum | the name as the Inspector shows it (`"enums_as_names": false` writes `5`) |
| `Color` | `<tint>#ff0000ff</tint>` (an array of floats if the hex form is not exact) |
| vectors, rects, matrices, packed number arrays | `<offset kind="array">0.5, -2.0</offset>` |
| other arrays | `<items kind="array">` with one `<item>` per element |
| nested resource, `Dictionary` | one child element per key; a key that is not an XML name: `<entry key="my key">`; empty: `kind="dictionary"` |
| `null` | `<icon kind="null"/>` |
| resource in its own file | its path: `<icon>res://icons/sword.tres</icon>` |

A nested resource has a `type` attribute only if its class differs from the declared type of the property. Text is escaped; comments and CDATA may be added by hand. Unlike JSON, XML keeps `int`, `float`, `bool` and `String` apart in `Variant` properties.

## One call per format

The same `Item` (`sword`) with each format:

**`serialize(sword, &"xml")`**
```xml
<?xml version="1.0" encoding="UTF-8"?>
<resource type="Item" format_version="1">
  <name>Sword</name>
  <count>1</count>
  <weight>0.5</weight>
  <rarity>Epic</rarity>
  <offset kind="array">0.5, -2.0</offset>
  <code kind="string">007</code>
</resource>
```

**`serialize(sword, &"json")`**
```json
{
  "$type": "Item",
  "$format_version": 1,
  "name": "Sword",
  "count": 1,
  "weight": 0.5,
  "rarity": "Epic",
  "offset": [
    0.5,
    -2.0
  ],
  "code": "007"
}
```

**`serialize(sword, &"ini")`**
```ini
[root]
$type="Item"
$format_version=1
name="Sword"
count=1
weight=0.5
rarity="Epic"
offset=Vector2(0.5, -2)
code="007"
```

**`serialize(sword, &"toml")`**
```toml
"$type" = "Item"
"$format_version" = 1
name = "Sword"
count = 1
weight = 0.5
rarity = "Epic"
offset = [0.5, -2.0]
code = "007"
```

**`serialize(list, &"csv")`** with `class_name ItemTable extends Resource` and `@export var entries: Array[Item] = [sword, potion]`:
```csv
name,count,weight,rarity,offset,code
Sword,1,0.5,Epic,"0.5, -2.0",007
Potion,3,0.5,Common,"0.0, 0.0",
```

```gdscript
var list := ResourceTextSerializer.deserialize(csv_text, &"csv", "ItemTable") # CSV needs the type hint.
```

## Adding a format (C++ modules)

A module registers a format with two functions (the TOML module does this for `"toml"`). `register_format()` is C++ only.

```cpp
#include "core/io/resource_text_serializer.h"

static Error _write_my_format(const Ref<Resource> &p_resource, const ResourceTextSerializer::Options &p_options, String &r_text, String &r_error) {
	Dictionary tree;
	Error err = ResourceTextSerializer::encode_resource(p_resource, p_options, true, tree, r_error);
	if (err != OK) {
		return err;
	}
	r_text = my_stringify(tree);
	return OK;
}

static Error _parse_my_format(const String &p_text, const String &p_type_hint, const ResourceTextSerializer::Options &p_options, Ref<Resource> &r_resource, String &r_error) {
	return ResourceTextSerializer::decode_resource(my_parse(p_text), p_type_hint, r_resource, r_error);
}

void initialize_my_module(ModuleInitializationLevel p_level) {
	if (p_level == MODULE_INITIALIZATION_LEVEL_SCENE) {
		ResourceTextSerializer::register_format("myformat", &_write_my_format, &_parse_my_format);
	}
}

void uninitialize_my_module(ModuleInitializationLevel p_level) {
	if (p_level == MODULE_INITIALIZATION_LEVEL_SCENE) {
		ResourceTextSerializer::unregister_format("myformat");
	}
}
```

The registry is thread-safe. Registering a name again replaces the format.

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS, Android, iOS | ✔ | |
| Web | ✔ | Files only in `user://` (IndexedDB) and the PCK. |

## Limitations

- CSV only for one typed array of flat records, and only with a type hint when loading.
- Properties without `PROPERTY_USAGE_STORAGE` are not written. External resources are written as paths.
- Cycles (a resource that contains itself) can't be written in any text format.
- XML namespaces, DTDs and schemas are ignored. YAML is not planned. XML is not read into plain `Dictionary`s.

Classes: [ResourceTextSerializer](Class-ResourceTextSerializer), [XMLWriter](Class-XMLWriter), [TOML](Class-TOML).
Issue: #5 (also #68)
