# Text serialization: JSON, INI, CSV, XML, TOML and YAML

Save any `Resource` as readable text that people can edit and other programs can read. Six formats share one API: `ResourceSaver` and `ResourceLoader` pick the format from the file extension, and `ResourceTextSerializer` turns a resource into a string and back. Each format also has a guide of its own: [JSON](JSON), [INI](INI), [CSV](CSV), [XML](XML), [TOML](TOML), [YAML](YAML).

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Choose a format](#choose-a-format)<br>
3\. [Save a resource in any format](#save-a-resource-in-any-format)<br>
4\. [Pick the format from a file name](#pick-the-format-from-a-file-name)<br>
5\. [Write compact, sorted text](#write-compact-sorted-text)<br>
6\. [Compare the output of the formats](#compare-the-output-of-the-formats)<br>
7\. [Add a format in a C++ module](#add-a-format-in-a-c-module)<br>
8\. [Platforms](#platforms)<br>
9\. [Limitations](#limitations)
<!-- /toc -->

## How it works

A resource is written with its stored properties (the ones with `PROPERTY_USAGE_STORAGE`, which includes every `@export`) and a type marker with its class name, so it loads back without a hint. Nested resources, arrays and dictionaries become nested structures; enums are written by name. The format is a value of the enum `ResourceTextSerializer.Format`; all options sit in one [`SerializerOptions`](Class-SerializerOptions) resource that every format reads. JSON, INI, CSV and XML are part of core; TOML and YAML are modules that are enabled by default.

Full API: [ResourceTextSerializer](Class-ResourceTextSerializer), [SerializerOptions](Class-SerializerOptions), [JSON](Class-JSON), [INI](Class-INI), [CSV](Class-CSV), [XML](Class-XML), [XMLWriter](Class-XMLWriter), [TOML](Class-TOML), [YAML](Class-YAML).

## Choose a format

| Format | Best for | Comments | Resources |
|---|---|---|---|
| [JSON](JSON) | data shared with web services and tools | no | any |
| [INI](INI) | flat settings people edit | yes, lost on save | any, one section per resource |
| [CSV](CSV) | tables edited in a spreadsheet | no | one typed array of flat records, load with a type hint |
| [XML](XML) | documents, exchange with other systems | yes, lost on save | any; keeps `int`, `float` and `String` apart |
| [TOML](TOML) | readable configuration files | yes, lost on save | any |
| [YAML](YAML) | hand-written, deeply nested configuration | yes, lost on save | any |

## Save a resource in any format

Give the file the extension of the format. `ResourceTextSerializer.serialize()` returns the same text as a string.

**GDScript**
```gdscript
var sword := Item.new() # class_name Item extends Resource
sword.name = "Sword"
ResourceSaver.save(sword, "user://sword.json") # or .ini, .xml, .toml, .yaml
var loaded := load("user://sword.json") as Item

var text := ResourceTextSerializer.serialize(sword, ResourceTextSerializer.FORMAT_YAML)
var copy := ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_YAML) as Item
```

**C#**
```csharp
var sword = new Item { Name = "Sword" }; // [GlobalClass] partial class Item : Resource
ResourceSaver.Save(sword, "user://sword.json");
var loaded = GD.Load<Item>("user://sword.json");

string text = ResourceTextSerializer.Serialize(sword, ResourceTextSerializer.Format.Yaml);
var copy = (Item)ResourceTextSerializer.Deserialize(text, ResourceTextSerializer.Format.Yaml);
```

**C++ (GDExtension)**
```cpp
Ref<Item> sword;
sword.instantiate();
sword->set_name("Sword");
ResourceSaver::get_singleton()->save(sword, "user://sword.json");
Ref<Item> loaded = ResourceLoader::get_singleton()->load("user://sword.json");

ResourceTextSerializer *serializer = ResourceTextSerializer::get_singleton();
String text = serializer->serialize(sword, ResourceTextSerializer::FORMAT_YAML);
Ref<Item> copy = serializer->deserialize(text, ResourceTextSerializer::FORMAT_YAML);
```

In C#, the file contains the C# property names (`Name`, `Count`).

## Pick the format from a file name

When the player chooses the file name, get the format from its extension. `FORMAT_MAX` means that no format has this extension; `is_format_available()` is `false` when the module of a format was left out of the build.

**GDScript**
```gdscript
var format := ResourceTextSerializer.get_format_from_extension(path.get_extension())
if format != ResourceTextSerializer.FORMAT_MAX and ResourceTextSerializer.is_format_available(format):
	FileAccess.open(path, FileAccess.WRITE).store_string(ResourceTextSerializer.serialize(sword, format))
```

**C#**
```csharp
var format = ResourceTextSerializer.GetFormatFromExtension(path.GetExtension());
if (format != ResourceTextSerializer.Format.Max && ResourceTextSerializer.IsFormatAvailable(format))
{
    using var file = FileAccess.Open(path, FileAccess.ModeFlags.Write);
    file.StoreString(ResourceTextSerializer.Serialize(sword, format));
}
```

**C++ (GDExtension)**
```cpp
ResourceTextSerializer *serializer = ResourceTextSerializer::get_singleton();
ResourceTextSerializer::Format format = serializer->get_format_from_extension(path.get_extension());
if (format != ResourceTextSerializer::FORMAT_MAX && serializer->is_format_available(format)) {
	FileAccess::open(path, FileAccess::WRITE)->store_string(serializer->serialize(sword, format));
}
```

Case and a leading dot don't matter: `get_format_from_extension(".YML")` returns `FORMAT_YAML`. `get_available_formats()` prints `[0, 1, 2, 3, 4, 5]` in a build with all formats.

## Write compact, sorted text

`SerializerOptions` is a resource too: save it as a `.tres` and edit it in the Inspector.

![Inspector of a SerializerOptions resource with Common, CSV, INI and XML options](images/Text-Serialization/insp-serializer-options.png)

Pass a `SerializerOptions` resource. Options a format doesn't use are ignored, so one options resource can serve every format. Without options (`null`), the project settings under `filesystem/resources/text_formats/` apply, the same ones `ResourceSaver` uses.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.indent = ""
options.sort_keys = true
print(ResourceTextSerializer.serialize(sword, ResourceTextSerializer.FORMAT_JSON, options))
```

**C#**
```csharp
var options = new SerializerOptions { Indent = "", SortKeys = true };
GD.Print(ResourceTextSerializer.Serialize(sword, ResourceTextSerializer.Format.Json, options));
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_indent("");
options->set_sort_keys(true);
UtilityFunctions::print(ResourceTextSerializer::get_singleton()->serialize(sword, ResourceTextSerializer::FORMAT_JSON, options));
```

Output:

```json
{"$format_version":1,"$type":"Item","code":"007","count":1,"name":"Sword","offset":[0.5,-2.0],"rarity":"Epic","weight":0.5}
```

Save the options as a `.tres` to reuse them as a preset. `include_type_marker` and `defaults` have no project setting on purpose: files without a type marker need a type hint to load.

## Compare the output of the formats

The same `Item` with default options. `Item` has `name`, `count`, `weight`, an enum `rarity`, a `Vector2` `offset` and a `String` `code`:

```gdscript
class_name Item extends Resource
enum Rarity { Common, Uncommon, Rare, Epic }
@export var name := ""
@export var count := 1
@export var weight := 0.5
@export var rarity := Rarity.Common
@export var offset := Vector2.ZERO
@export var code := ""
```

**JSON**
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

**INI**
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

**XML**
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

**TOML**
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

**YAML**
```yaml
$type: Item
$format_version: 1
name: Sword
count: 1
weight: 0.5
rarity: Epic
offset: [0.5, -2.0]
code: "007"
```

**CSV**, for `class_name ItemTable extends Resource` with `@export var entries: Array[Item]` holding a sword and a potion:
```csv
name,count,weight,rarity,offset,code
Sword,1,0.5,Epic,"0.5, -2.0",007
Potion,3,0.5,Common,"0.0, 0.0",
```

## Add a format in a C++ module

An engine module can implement a value of the `Format` enum with a write and a parse function. The TOML and YAML modules work this way. This is C++ only (engine modules, not GDExtension).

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
		ResourceTextSerializer::register_format(ResourceTextSerializer::FORMAT_YAML, &_write_my_format, &_parse_my_format);
	}
}

void uninitialize_my_module(ModuleInitializationLevel p_level) {
	if (p_level == MODULE_INITIALIZATION_LEVEL_SCENE) {
		ResourceTextSerializer::unregister_format(ResourceTextSerializer::FORMAT_YAML);
	}
}
```

`encode_resource()` and `decode_resource()` do the mapping between resource and tree, so a module only writes and parses text. Registering a format again replaces it.

## Platforms

All platforms, no threads. On the Web, files can be written only to `user://` (IndexedDB); `res://` files come from the PCK.

## Limitations

- Only stored properties are written. External resources are written as their paths.
- A resource that contains itself can't be written.
- CSV fits only one typed array of flat records and needs a type hint to load.
- Comments in a hand-edited file are lost when the file is saved again.
- Custom formats from scripts or GDExtension are not possible yet; the formats are a fixed enum.

Issues: #5, #68, #73, #93
