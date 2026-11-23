# XML for any Resource, and one serialize()/deserialize() for all text formats

<!-- toc -->
**Contents**

1\. [Introduction](#introduction)<br>
2\. [References](#references)<br>
3\. [What is not covered](#what-is-not-covered)<br>
4\. [Naming convention](#naming-convention)<br>
5\. [Example resources](#example-resources)<br>
6\. [Saving and loading XML files](#saving-and-loading-xml-files)<br>
7\. [The XML layout](#the-xml-layout)<br>
8\. [serialize() and deserialize()](#serialize-and-deserialize)<br>
9\. [One call per format](#one-call-per-format)<br>
10\. [Adding a format (C++ modules)](#adding-a-format-c-modules)<br>
11\. [Limitations](#limitations)
<!-- /toc -->

## Introduction

Any `Resource` can be saved and loaded as **XML**, like JSON, INI and CSV ([05-feature-resource-text-formats](05-feature-resource-text-formats)) and TOML ([36-feature-toml-module](36-feature-toml-module)). `ResourceSaver` and `ResourceLoader` pick XML from the extension `.xml`.

All text formats now have **one entry point**: `ResourceTextSerializer.serialize(resource, format, options)` and `ResourceTextSerializer.deserialize(text, format, type_hint)`, with the format given by name (`&"json"`, `&"ini"`, `&"csv"`, `&"xml"`, `&"toml"`). `get_formats()` lists them. Modules add their own formats; the TOML module adds `"toml"`.

## References

- [Class-ResourceTextSerializer](Class-ResourceTextSerializer), [Class-TOML](Class-TOML), [Class-XMLWriter](Class-XMLWriter)
- Issue: [#68](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/68); builds on [#5](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/5) and [#36](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/36)
- Checks: [`68-feature-xml-and-unified-serializer/`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/68-feature-xml-and-unified-serializer) in godot-custom-build-project

## What is not covered

- YAML (not planned).
- Registering a text format from GDScript or C#: `register_format()` is C++ only (engine modules).
- XML namespaces, DTDs and schemas: the XML reader ignores them.

## Naming convention

Two levels, the same verbs in every class:

| Level | Converts | Methods | Classes |
|---|---|---|---|
| Data | `Variant`/`Dictionary`/`Array` <-> text | `parse(text) -> Error` (instance, with error line and message), `parse_string(text) -> Variant` (static), `stringify(data, ...) -> String` (static) | `JSON`, `TOML` |
| Resource | `Resource` <-> text | `serialize(resource, options = {}) -> String`, `deserialize(text, type_hint = "") -> Resource` | `ResourceTextSerializer` (with a `format` argument), `TOML` |

The earlier methods `resource_to_json()`/`json_to_resource()`, `resource_to_ini()`/`ini_to_resource()`, `resource_to_csv()`/`csv_to_resource()` and `TOML.resource_to_toml()`/`toml_to_resource()` are replaced:

| Before | Now |
|---|---|
| `ResourceTextSerializer.resource_to_json(res)` | `ResourceTextSerializer.serialize(res, &"json")` |
| `ResourceTextSerializer.json_to_resource(text)` | `ResourceTextSerializer.deserialize(text, &"json")` |
| `ResourceTextSerializer.csv_to_resource(text, "List", { "delimiter": ";" })` | `ResourceTextSerializer.deserialize(text, &"csv", "List", { "delimiter": ";" })` |
| `TOML.resource_to_toml(res)` | `TOML.serialize(res)` or `ResourceTextSerializer.serialize(res, &"toml")` |
| `TOML.toml_to_resource(text)` | `TOML.deserialize(text)` or `ResourceTextSerializer.deserialize(text, &"toml")` |

`resource_to_dictionary()` and `dictionary_to_resource()` stay: they work on the tree, not on text.

## Example resources

**GDScript**
```gdscript
# item.gd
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
# inventory.gd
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

**C#**
```csharp
using Godot;
using Godot.Collections;

[GlobalClass]
public partial class Item : Resource
{
    public enum RarityEnum { Common, Rare, Epic = 5 }

    [Export] public string Name { get; set; } = "";
    [Export] public int Count { get; set; } = 1;
    [Export] public float Weight { get; set; } = 1.0f;
    [Export] public RarityEnum Rarity { get; set; } = RarityEnum.Common;
    [Export] public Vector2 Offset { get; set; } = Vector2.Zero;
    [Export] public string Code { get; set; } = "";
}

[GlobalClass]
public partial class Inventory : Resource
{
    [Export] public string OwnerName { get; set; } = "";
    [Export] public int Gold { get; set; }
    [Export] public Color Tint { get; set; } = Colors.White;
    [Export] public Item MainHand { get; set; }
    [Export] public Array<Item> Items { get; set; } = new();
    [Export] public Dictionary<string, int> Scores { get; set; } = new();
    [Export] public Dictionary Notes { get; set; } = new();
    [Export] public Variant Anything { get; set; }
}
```

In C#, the stored property names are the C# names (`OwnerName`, `MainHand`), so the XML elements are named `<OwnerName>`, `<MainHand>` and enum values are `Common`, `Epic`. The examples below show the GDScript classes.

## Saving and loading XML files

**GDScript**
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

**C#**
```csharp
var sword = new Item { Name = "Sword", Weight = 0.5f, Rarity = Item.RarityEnum.Epic, Offset = new Vector2(0.5f, -2.0f), Code = "007" };
var potion = new Item { Name = "Potion", Count = 3, Weight = 0.5f };
var inv = new Inventory
{
    OwnerName = "Ada",
    Gold = 250,
    Tint = Colors.Red,
    MainHand = sword,
    Items = new Array<Item> { potion },
    Scores = new Dictionary<string, int> { { "ann", 10 }, { "my key", 20 } },
    Notes = new Dictionary { { "lives", 3 }, { "ratio", 1.0 } },
    Anything = new Array { 1, "3", default },
};

ResourceSaver.Save(inv, "user://inventory.xml");
var loaded = ResourceLoader.Load<Inventory>("user://inventory.xml");
GD.Print(loaded.MainHand.Name); // Prints Sword
```

**C++ (GDExtension)**
```cpp
Ref<Resource> inv = make_inventory(); // An Inventory as above.
ResourceSaver::get_singleton()->save(inv, "user://inventory.xml");
Ref<Resource> loaded = ResourceLoader::get_singleton()->load("user://inventory.xml");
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

The root element `<resource type="…">` is the **type marker**: only `.xml` files with it are loaded as resources. Other XML files in the project (for example data for another tool) are left to other loaders. With a type hint, `ResourceLoader.load(path, "Inventory")` reads any root element as that type.

## The XML layout

| Value | XML |
|---|---|
| `String` | `<name>Sword</name>`; text that would read as a number or boolean gets `kind="string"`: `<code kind="string">007</code>`; an empty string is `<code/>`; whitespace only is CDATA |
| `int`, `float`, `bool` | `<gold>250</gold>`, `<ratio>1.0</ratio>` (a float always has a `.`), `<flag>true</flag>` |
| enum | the name as the Inspector shows it: `EPIC` → `<rarity>Epic</rarity>` (option `"enums_as_names": false` writes `5`) |
| `Color` | `<tint>#ff0000ff</tint>` (an array of floats if the hex form is not exact) |
| vectors, rects, matrices, packed number arrays | `<offset kind="array">0.5, -2.0</offset>` |
| other arrays | `<items kind="array">` with one `<item>` per element |
| nested resource, `Dictionary` | one child element per key; a key that is not an XML name: `<entry key="my key">`; empty: `kind="dictionary"` |
| `null` | `<icon kind="null"/>` |
| resource in its own file | its path: `<icon>res://icons/sword.tres</icon>` |

A nested resource has a `type` attribute only if its class differs from the declared type of the property. Text is escaped (`&amp;`, `&lt;`, `&gt;`, `&#13;`); comments and CDATA sections may be added by hand. Unlike JSON, XML keeps `int`, `float`, `bool` and `String` apart in properties of type `Variant`.

## serialize() and deserialize()

**GDScript**
```gdscript
var text := ResourceTextSerializer.serialize(inv, &"xml")
var copy := ResourceTextSerializer.deserialize(text, &"xml") as Inventory

var compact := ResourceTextSerializer.serialize(inv, &"json", { "indent": "", "enums_as_names": false })
print(ResourceTextSerializer.get_formats()) # Prints ["json", "ini", "csv", "xml", "toml"]
print(ResourceTextSerializer.has_format(&"toml")) # Prints true if the TOML module is built
```

**C#**
```csharp
string text = ResourceTextSerializer.Serialize(inv, "xml");
var copy = (Inventory)ResourceTextSerializer.Deserialize(text, "xml");

string compact = ResourceTextSerializer.Serialize(inv, "json", new Dictionary { { "indent", "" }, { "enums_as_names", false } });
GD.Print(string.Join(", ", ResourceTextSerializer.GetFormats())); // Prints json, ini, csv, xml, toml
```

**C++ (GDExtension)**
```cpp
ResourceTextSerializer *serializer = ResourceTextSerializer::get_singleton();
String text = serializer->serialize(inv, "xml");
Ref<Resource> copy = serializer->deserialize(text, "xml");
PackedStringArray formats = serializer->get_formats();
```

`serialize()` returns exactly the text that `ResourceSaver` writes into a file with that extension. Options (missing ones come from the project settings under `filesystem/resources/text_formats/`):

| Option | Formats | Meaning |
|---|---|---|
| `"indent"` | JSON, XML | indentation; `""` writes one line |
| `"enums_as_names"` | all | enums as names or numbers |
| `"plain"` | INI | values without type syntax |
| `"delimiter"` | CSV | one character; also for `deserialize()` |
| `"defaults"` | JSON, INI | root values equal to this resource are not written |

## One call per format

The same `Item` (`sword` above) with each format:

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

**`serialize(list, &"csv")`** with `class_name ItemTable extends Resource` and `@export var entries: Array[Item] = [sword, potion]` (CSV only takes list resources and has no type marker):
```csv
name,count,weight,rarity,offset,code
Sword,1,0.5,Epic,"0.5, -2.0",007
Potion,3,0.5,Common,"0.0, 0.0",
```

```gdscript
var list := ResourceTextSerializer.deserialize(csv_text, &"csv", "ItemTable") # CSV needs the type hint.
```

## Adding a format (C++ modules)

A module registers a format with two functions; the TOML module does this for `"toml"`:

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

The registry is thread-safe; `serialize()` and `deserialize()` can be called from any thread. Registering a name again replaces the format.

## Limitations

- XML namespaces are not supported; `xmlns` and prefixed attributes in hand-written files are ignored.
- Cycles (a resource that contains itself) can't be written, in any text format.
- `register_format()` is C++ only.
- Platforms: pure text conversion; works on Windows, Linux, macOS, Android, iOS and Web. Files in `user://`, or read-only in `res://` of an export.
