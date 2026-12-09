# Text serialization: JSON, INI, CSV, XML, TOML and YAML

Text files that people edit and other programs read, in two ways. **Data files**: a plain `.ini`, `.csv`, `.xml`, `.toml`, `.yaml` or `.json` file loads as a resource that holds its parsed data, opens in the script editor with highlighting and live errors, and shows its data in the Inspector. **Your own resources**: any `Resource` saves as text in one of these formats and loads back as its class. Each format has a guide: [JSON](JSON), [INI](INI), [CSV](CSV), [XML](XML), [TOML](TOML), [YAML](YAML). To check data files against a list of fields, see [Data Schemas](Data-Schemas).

<!-- toc -->
**Contents**

1\. [In the editor](#in-the-editor)<br>
2\. [Choose a format](#choose-a-format)<br>
3\. [Data files as resources](#data-files-as-resources)<br>
4\. [Save your own resource in any format](#save-your-own-resource-in-any-format)<br>
5\. [Options](#options)<br>
6\. [Compare the formats](#compare-the-formats)<br>
7\. [Add a format in a C++ module](#add-a-format-in-a-c-module)<br>
8\. [Further](#further)
<!-- /toc -->

## In the editor

Double-click a data file in the FileSystem dock: it opens as text in the script editor, like a `.json` file. CSV, XML, TOML and YAML get their own highlighting (INI keeps the `ConfigFile` highlighting), and every format is parsed on the editor's idle timer while you type. A line with an error is marked and the status line shows the message; with a [data schema](Data-Schemas), schema issues show the same way.

![An XML file in the script editor with a missing slash: line 7 is marked and the status line says "Line 7: </level> does not close <spawn> (line 5)."](images/Text-Serialization/text-editor-error.png)

A file with a syntax error still opens, with a warning in the Output panel, so a typo never locks you out. Select the file once instead of double-clicking, and the Inspector shows its parsed `data`, here a TOML file with a nested table and an array of tables:

![Inspector of a TOML file: Data with title, a server Dictionary containing limits, and a maps Array](images/Text-Serialization/insp-data.png)

An edit in the Inspector changes `data`, so comments and formatting of the file are lost on the next save; to keep them, edit the text. A `.csv` file whose header has no language code is imported with **CSV Dataset** and loads as `CSV`; one with a language column is imported as a translation ([CSV](CSV#data-csv-or-translation-csv)). Both open in the **CSV Table** dock.

## Choose a format

| | ConfigFile | JSON | INI | CSV | XML | TOML | YAML |
|---|---|---|---|---|---|---|---|
| Shape | sections and keys | any tree | sections and keys | rows and columns | element tree | tables | any tree |
| `load()` of a plain file returns | (not a resource) | `JSON` | `INI` | `CSV` (import mode **CSV Dataset**) | `XML` | `TOML` | `YAML` |
| Comments | lost on save | none | kept until `data` changes | none | kept until `data` changes | kept until `data` changes | kept until `data` changes |
| Godot types (`Vector2`, ...) | yes | no | yes (Godot Variant style) | no, text only | no, text only | no | no |
| Other tools can read it | no | yes | yes (Plain style) | yes | yes | yes | yes |
| Save your own resource | no | any | any, one section per resource | one typed array of flat records | any | any | any |
| Module | core | core | core | core | core | `toml` | `yaml` |

Use `ConfigFile` or [INI](INI) for flat settings, [CSV](CSV) for tables from a spreadsheet, [XML](XML) for documents with attributes, [TOML](TOML) for typed configuration, [YAML](YAML) for nested data written by hand and [JSON](JSON) for data from web services.

## Data files as resources

`INI`, `CSV`, `XML`, `TOML` and `YAML` share the base class [TextDataFile](Class-TextDataFile); `JSON` is Godot's own class. Each holds the parsed text in `data` and adds typed access on top:

| Class | `data` | Access |
|---|---|---|
| `INI` | `Dictionary` of sections | `get_value(section, key)`, the `ConfigFile` API, `to_config_file()` |
| `CSV` | `Array` of `PackedStringArray` rows, plus `header` | `get_cell(row, column)`, `find_column(name)`, typed rows with a schema |
| `XML` | `Dictionary` of the root element | `get_root()`, `find_first(path)`, `find_all(path)` as [XMLElement](Class-XMLElement) |
| `TOML` | `Dictionary` | `get_value("server.limits", key)` |
| `YAML` | any `Variant` | `get_value("enemies/0/hp")`, several documents |
| `JSON` | any `Variant` | `data` |

Which call to use depends on where the file is:

| Where | Use |
|---|---|
| `res://` (shipped with the game, read-only in exports) | `load()`, `preload()`, `@export`: cached and shared, so change a copy. |
| `user://`, mods, files the player picks | `load(path)` and `save(path)` on a new instance: like `ConfigFile`, no cache. |
| Text you already have (network, a string) | static `parse_string(text)`, or `parse(text)` on an instance when you need the error line. |

**GDScript**
```gdscript
var server := load("res://data/server.toml") as TOML # res://, cached
print(server.get_value("server.limits", "players")) # Prints 16

var saves := INI.new() # user://
if saves.load("user://saves.ini") != OK:
	saves.set_value("slot1", "level", 1)
saves.save("user://saves.ini")

var sections := INI.parse_string("[a]\nb=1\n") # a String you already have
```

**C#**
```csharp
var server = GD.Load<Toml>("res://data/server.toml");
GD.Print(server.GetValue("server.limits", "players")); // Prints 16

var saves = new Ini();
if (saves.Load("user://saves.ini") != Error.Ok)
    saves.SetValue("slot1", "level", 1);
saves.Save("user://saves.ini");

var sections = Ini.ParseString("[a]\nb=1\n");
```

**C++ (GDExtension)**
```cpp
Ref<TOML> server = ResourceLoader::get_singleton()->load("res://data/server.toml");
UtilityFunctions::print(server->get_value("server.limits", "players")); // Prints 16

Ref<INI> saves;
saves.instantiate();
if (saves->load("user://saves.ini") != OK) {
	saves->set_value("slot1", "level", 1);
}
saves->save("user://saves.ini");

Dictionary sections = INI::parse_string("[a]\nb=1\n");
```

`ResourceSaver.save(data_file, path)` writes the plain text of the format, never a type marker. `parse(text, true)` keeps the text, and saving an unchanged resource writes it back as it was, comments included. The editor keeps the text of the files it opens; exported games don't, to save memory on mobile and the Web. Any change of `data` (`set_value()`, `set_cell()`, an `XMLElement` write, an Inspector edit) drops the kept text.

## Save your own resource in any format

Give the file the extension of the format. The editor's **New Resource** and **Save As** dialogs offer a class only its own extensions (`.json` for `JSON`, `.ini` and `.cfg` for `INI`, `.csv` and `.tsv` for `CSV`, `.yaml` and `.yml` for `YAML`) plus `.tres` and `.res`; writing your own resource as JSON, INI, CSV, XML, TOML or YAML is done from code, as below. A resource is written with its stored properties (everything with `@export`) and a type marker with its class name, so it loads back as your class, not as a data file. Nested resources, arrays and dictionaries become nested structures; enums are written by name. `ResourceTextSerializer.serialize()` returns the same text as a string.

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

In C#, the file contains the C# property names (`Name`, `Count`). A hand-written file without a type marker loads as the data file of its format; pass the class name as type hint to get your resource: `ResourceLoader.load("res://items/shield.yaml", "Item")`. CSV has no room for a marker and always needs the hint.

When the player chooses the file name, get the format from its extension: `get_format_from_extension(".YML")` returns `FORMAT_YAML` (case and a leading dot don't matter), `FORMAT_MAX` means no format has this extension, and `is_format_available()` is `false` when the module of a format was left out of the build.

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

## Options

All options sit in one [SerializerOptions](Class-SerializerOptions) resource that every format reads; options a format doesn't use are ignored. Save one as a `.tres` to reuse it as a preset, and edit it in the Inspector:

![Inspector of a SerializerOptions resource with Common, CSV, INI and XML options](images/Text-Serialization/insp-serializer-options.png)

Pass it to `serialize()` and `stringify()`, or assign it to `options` of a data file. Without options (`null`), the project settings under **Filesystem > Resources > Text Formats** apply (`filesystem/resources/text_formats/`): `enums_as_names`, `sort_keys` and `full_precision_floats` in [SerializerOptions](Class-SerializerOptions). The text properties of each format (`indent`, `delimiter`, `headers`, `value_style`, `root_key`, `spacing`, `cell_style`, `declaration`) come from the format instance: [CSV](Class-CSV), [INI](Class-INI), [JSON](Class-JSON), [XML](Class-XML), [YAML](Class-YAML), [TOML](Class-TOML). Filters: [Property-Filter](Property-Filter). Plain data files always load with these project defaults, because a plain file has no room for options.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.sort_keys = true
var json := JSON.new()
json.indent = ""
print(ResourceTextSerializer.serialize(sword, ResourceTextSerializer.FORMAT_JSON, options, json))
```

**C#**
```csharp
var options = new SerializerOptions { SortKeys = true };
var json = new Json { Indent = "" };
GD.Print(ResourceTextSerializer.Serialize(sword, ResourceTextSerializer.Format.Json, options, json));
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_sort_keys(true);
Ref<JSON> json;
json.instantiate();
json->set_indent("");
UtilityFunctions::print(ResourceTextSerializer::get_singleton()->serialize(sword, ResourceTextSerializer::FORMAT_JSON, options, json));
```

Output:

```json
{"$format_version":1,"$type":"Item","code":"007","count":1,"name":"Sword","offset":[0.5,-2.0],"rarity":"Epic","weight":0.5}
```

`include_metadata` and `defaults` have no project setting on purpose: files without a type marker need a type hint to load.

## Compare the formats

The same `Item` with default options:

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

An engine module can implement a value of the `ResourceTextSerializer.Format` enum with a write and a parse function; the TOML and YAML modules work this way. This is for engine modules, not GDExtension.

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

`encode_resource()` and `decode_resource()` map between resource and tree, so a module only writes and parses text. Registering a format again replaces it. A plain data file class of a module derives from `TextDataFile` and registers its own loader and saver, as `TOML` and `YAML` do.

## Further

- **Limits:** only stored properties are written; external resources are written as their paths, and a resource that contains itself can't be written. Comments survive only while `data` is unchanged and the text was kept. Plain files can't store `SerializerOptions`; set `options` in code. Custom formats from scripts or GDExtension are not possible; the formats are a fixed enum.
- **Platforms:** all, including the Web export: parsing is pure code without threads or native libraries. The type check of a plain file reads only its first 4 KB, and a file is parsed once. `res://` is read-only in exported games; save to `user://` (IndexedDB on the Web). Without the `toml` or `yaml` module (`module_toml_enabled=no`, `module_yaml_enabled=no`), the class, its loader and its highlighter are gone.
- **Related:** [Data Schemas](Data-Schemas), [Simple Resource Formats](Simple-Resource-Formats) (a format of your own with two functions), [Settings Servers](Settings-Servers) (player settings in these formats).
- Test project: [`text-serialization`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/text-serialization) (the `Item`, `ItemTable`, `GameSettings` and other example classes of this page)
- Class reference: [ResourceTextSerializer](Class-ResourceTextSerializer), [SerializerOptions](Class-SerializerOptions), [TextDataFile](Class-TextDataFile), [JSON](Class-JSON), [INI](Class-INI), [CSV](Class-CSV), [XML](Class-XML), [XMLElement](Class-XMLElement), [XMLWriter](Class-XMLWriter), [TOML](Class-TOML), [YAML](Class-YAML).

Issues: #5, #68, #73, #93, #268, #278, #392, #393
