# Text serialization: JSON, INI, CSV, XML, TOML and YAML

Any `Resource` can be saved and loaded as **JSON**, **INI**, **CSV** or **XML** (and [TOML](TOML) and [YAML](YAML) with their modules), based on its stored properties (`PROPERTY_USAGE_STORAGE`). `ResourceSaver` and `ResourceLoader` pick the format from the file extension. `ResourceTextSerializer` does the same with strings, with one `serialize()`/`deserialize()` for every format. The format is a value of the enum `ResourceTextSerializer.Format`; options are a typed [`SerializerOptions`](Class-SerializerOptions) resource. Each format also has its own class ([`JSON`](Class-JSON), [`XML`](Class-XML), [`INI`](Class-INI), [`CSV`](Class-CSV), [`TOML`](Class-TOML), [`YAML`](Class-YAML)) that reads and writes plain data and has `serialize()`/`deserialize()` for resources.

<!-- toc -->
**Contents**

1\. [Which format](#which-format)<br>
2\. [Quick start](#quick-start)<br>
3\. [Reference](#reference)<br>
4\. [Format classes](#format-classes)<br>
&emsp;4.1\. [XML](#xml)<br>
&emsp;4.2\. [INI](#ini)<br>
&emsp;4.3\. [CSV](#csv)<br>
&emsp;4.4\. [Resources with the format classes](#resources-with-the-format-classes)<br>
5\. [Options](#options)<br>
6\. [Tables as CSV](#tables-as-csv)<br>
7\. [XML example](#xml-example)<br>
8\. [One call per format](#one-call-per-format)<br>
9\. [Adding a format (C++ modules)](#adding-a-format-c-modules)<br>
10\. [Platforms](#platforms)<br>
11\. [Limitations](#limitations)
<!-- /toc -->

## Which format

One guide per format: [JSON](JSON), [INI](INI), [CSV](CSV), [XML](XML), [TOML](TOML), [YAML](YAML).

| Format | Data | Resources | Comments | Best for |
|---|---|---|---|---|
| [JSON](JSON) | any `Variant` tree | nested objects, `"$type"` | no | data shared with web services and tools |
| [INI](INI) | sections of flat keys | one section per resource | yes (`;`, `#`), lost on save | simple settings people edit |
| [CSV](CSV) | rows (`Dictionary` or `PackedStringArray`), cells are `String`s | one typed array of flat records, type hint needed | no | tables edited in a spreadsheet |
| [XML](XML) | element tree with attributes and mixed text | `<resource type="...">`, keeps `int`/`float`/`String` apart | yes, lost on save | documents and exchange with other systems |
| [TOML](TOML) | tables and arrays | `"$type"`, nested tables | yes, lost on save | readable configuration files |
| [YAML](YAML) | maps and lists | `$type`, nested maps | yes, lost on save | hand-written, deeply nested configuration |

The formats are a choice of text, not of code: `ResourceTextSerializer.serialize(res, format)` switches between them, and the options in [Options](#options) apply to all of them.

## Quick start

**GDScript**
```gdscript
var settings := AudioSettings.new() # class_name AudioSettings extends Resource
settings.master_volume = 0.8
ResourceSaver.save(settings, "user://audio.json") # also .ini, .xml, .toml
var loaded := ResourceLoader.load("user://audio.json") as AudioSettings

var text := ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_JSON)
var copy := ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_JSON) as AudioSettings
```

**C#**
```csharp
var settings = new AudioSettings(); // [GlobalClass] Resource
settings.MasterVolume = 0.8f;
ResourceSaver.Save(settings, "user://audio.json");
var loaded = ResourceLoader.Load<AudioSettings>("user://audio.json");

string text = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Json);
Resource copy = ResourceTextSerializer.Deserialize(text, ResourceTextSerializer.Format.Json);
```

**C++ (GDExtension)**
```cpp
Ref<AudioSettings> settings;
settings.instantiate();
ResourceSaver::get_singleton()->save(settings, "user://audio.json");
Ref<AudioSettings> loaded = ResourceLoader::get_singleton()->load("user://audio.json");

String text = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_JSON);
Ref<Resource> copy = ResourceTextSerializer::get_singleton()->deserialize(text, ResourceTextSerializer::FORMAT_JSON);
```

In C#, the stored property names are the C# names (`OwnerName`, `MainHand`), so files contain `<OwnerName>` and enum values like `Common`. The examples below use the GDScript names.

## Reference

| Format | Extension | `Format` value (C#) | Type marker | Notes |
|---|---|---|---|---|
| JSON | `.json` | `FORMAT_JSON` (`Format.Json`) | `"$type"` | A plain `.json` file without the marker still loads as a `JSON` resource. |
| INI | `.ini` | `FORMAT_INI` (`Format.Ini`) | `$type` | Option `ini_plain_values` writes values other tools can read. |
| CSV | `.csv` | `FORMAT_CSV` (`Format.Csv`) | none | One typed array of flat records; load with a type hint. Check with `can_serialize()`. |
| XML | `.xml` | `FORMAT_XML` (`Format.Xml`) | `<resource type="…">` | Other XML files are left to other loaders. |
| TOML | `.toml` | `FORMAT_TOML` (`Format.Toml`) | `"$type"` | Needs the TOML module. See [TOML](TOML). |
| YAML | `.yaml`, `.yml` | `FORMAT_YAML` (`Format.Yaml`) | `$type` | Needs the YAML module. Other YAML files are left to other loaders. See [YAML](YAML). |

The `Format` enum is always bound, also when a format has no implementation in the build. `is_format_available(format)` checks one format, `get_available_formats()` returns the available ones as a `PackedInt32Array`. A format without implementation prints an error and `serialize()`/`deserialize()` return an empty result. `get_format_extension(format)` gives the extension without a dot, `get_format_from_extension(extension)` the format of an extension (`FORMAT_MAX` if there is none; case and a leading dot are ignored), for example with `path.get_extension()`. `serialize()` returns exactly the text `ResourceSaver` writes into a file with that extension when the options are `null`. `can_serialize(resource, format)` tells whether a resource can be written in a format (the CSV check).

**GDScript**
```gdscript
print(ResourceTextSerializer.get_available_formats()) # [0, 1, 2, 3, 4, 5] with the TOML and YAML modules
var format := ResourceTextSerializer.get_format_from_extension("user://audio.ini".get_extension())
if format != ResourceTextSerializer.FORMAT_MAX and ResourceTextSerializer.is_format_available(format):
	var text := ResourceTextSerializer.serialize(settings, format)
```

**C#**
```csharp
GD.Print(string.Join(", ", ResourceTextSerializer.GetAvailableFormats())); // 0, 1, 2, 3, 4, 5 with the TOML and YAML modules
var format = ResourceTextSerializer.GetFormatFromExtension("user://audio.ini".GetExtension());
if (format != ResourceTextSerializer.Format.Max && ResourceTextSerializer.IsFormatAvailable(format))
{
    string text = ResourceTextSerializer.Serialize(settings, format);
}
```

**C++ (GDExtension)**
```cpp
ResourceTextSerializer *serializer = ResourceTextSerializer::get_singleton();
ResourceTextSerializer::Format format = serializer->get_format_from_extension(String("user://audio.ini").get_extension());
if (format != ResourceTextSerializer::FORMAT_MAX && serializer->is_format_available(format)) {
	String text = serializer->serialize(settings, format);
}
```

Method names (the same verbs in every class):

| Level | Converts | Methods | Classes |
|---|---|---|---|
| Data | `Variant`/`Dictionary`/`Array` <-> text | `parse(text) -> Error`, `parse_string(text) -> Variant` (static), `stringify(data, ...) -> String` (static); after `parse()`: `get_data()`, `get_error_line()`, `get_error_message()` | `JSON`, `XML`, `INI`, `CSV`, `TOML`, `YAML` |
| Resource | `Resource` <-> text | `serialize(resource, options = null) -> String`, `deserialize(text, type_hint = "", options = null) -> Resource` (static) | `ResourceTextSerializer` (with a `format` argument), `JSON`, `XML`, `INI`, `CSV`, `TOML`, `YAML` |

`resource_to_dictionary(resource, options = null)` and `dictionary_to_resource(data, type_hint)` work on the tree, not on text.

## Format classes

`XML`, `INI` and `CSV` read and write any text of their format as plain data, the way `JSON`, `TOML` and `YAML` do. They are `RefCounted` classes in core (no module needed). `parse()` keeps the result and the error with its line; the static `parse_string()` returns the data directly and prints an error. In C# the classes are called `Xml`, `Ini`, `Csv` and `Json`.

| Class | Data | Options used by `stringify()` | Errors with line |
|---|---|---|---|
| [`XML`](Class-XML) | `Dictionary` of the root element: `name`, `attributes`, `children`, `text` | `indent`, `xml_declaration`, `sort_keys` (attributes) | end tag does not match, element not closed, no or a second root element |
| [`INI`](Class-INI) | `Dictionary` of sections, each a `Dictionary` of keys; keys before the first header are in section `""` | `ini_plain_values`, `sort_keys` | header without `]`, line without `=` |
| [`CSV`](Class-CSV) | `Array` of `Dictionary` per row (with headers) or of `PackedStringArray` (without) | `csv_delimiter`, `csv_headers`, `sort_keys` (columns) | quoted cell not closed, row longer than the header |
| [`JSON`](Class-JSON) | any `Variant` | `indent`, `sort_keys` (arguments of `stringify()`) | Godot's JSON parser |

### XML

Every element is a `Dictionary` with the keys `"name"` (tag), `"attributes"` (`Dictionary` of `String`s), `"children"` (elements and text in document order, so mixed content such as `<p>Hello <b>big</b> world</p>` stays in order) and `"text"` (the direct text joined). Indentation between elements is dropped, CDATA becomes text, comments and the declaration are skipped. `XML.parse_string(XML.stringify(data)) == data` for every result of `parse_string()`.

**GDScript**
```gdscript
var xml := XML.new()
if xml.parse("<window width=\"1280\">\n  <title>Game</title>\n</window>") == OK:
	var root := xml.get_data()
	print(root["attributes"]["width"]) # Prints 1280
	print(root["children"][0]["text"]) # Prints Game
else:
	print(xml.get_error_message()) # "Line 2: ..."; get_error_line() returns the line alone.

var options := SerializerOptions.new()
options.xml_declaration = false
print(XML.stringify({ "name": "note", "attributes": { "to": "Ann" }, "text": "Hi & bye" }, options))
# Prints <note to="Ann">Hi &amp; bye</note>
```

**C#**
```csharp
var xml = new Xml();
if (xml.Parse("<window width=\"1280\">\n  <title>Game</title>\n</window>") == Error.Ok)
{
    var root = xml.GetData();
    GD.Print(root["attributes"].AsGodotDictionary()["width"]); // Prints 1280
    GD.Print(root["children"].AsGodotArray()[0].AsGodotDictionary()["text"]); // Prints Game
}
else
{
    GD.Print(xml.GetErrorMessage()); // "Line 2: ..."; GetErrorLine() returns the line alone.
}

var note = new Godot.Collections.Dictionary
{
    { "name", "note" },
    { "attributes", new Godot.Collections.Dictionary { { "to", "Ann" } } },
    { "text", "Hi & bye" },
};
GD.Print(Xml.Stringify(note, new SerializerOptions { XmlDeclaration = false })); // Prints <note to="Ann">Hi &amp; bye</note>
```

**C++ (GDExtension)**
```cpp
Ref<XML> xml;
xml.instantiate();
if (xml->parse("<window width=\"1280\">\n  <title>Game</title>\n</window>") == OK) {
	Dictionary root = xml->get_data();
	Dictionary attributes = root["attributes"];
	UtilityFunctions::print(attributes["width"]); // Prints 1280
} else {
	UtilityFunctions::print(xml->get_error_message()); // "Line 2: ..."; get_error_line() returns the line alone.
}
```

### INI

Values are read and written in Godot's `Variant` syntax, like `ConfigFile` (`name="Ann"`, `pos=Vector2(1, 2)`). With `SerializerOptions.ini_plain_values` they are plain text other tools can read (`device=Speakers (USB)`, `mute=false`). Reading understands both; text that is neither a number, a boolean, `null` nor Godot syntax stays a `String`. A section that appears twice is merged.

**GDScript**
```gdscript
var ini := INI.new()
if ini.parse("version=2\n[video]\nsize=Vector2i(1280, 720)\n") == OK:
	print(ini.get_data()[""]["version"]) # Prints 2
	print(ini.get_data()["video"]["size"]) # Prints (1280, 720)

var plain := SerializerOptions.new()
plain.ini_plain_values = true
var text := INI.stringify({ "audio": { "volume": 0.5, "device": "Speakers (USB)" } }, plain)
# [audio]
# volume=0.5
# device=Speakers (USB)
```

**C#**
```csharp
var ini = new Ini();
if (ini.Parse("version=2\n[video]\nsize=Vector2i(1280, 720)\n") == Error.Ok)
    GD.Print(ini.GetData()["video"].AsGodotDictionary()["size"]); // Prints (1280, 720)

var audio = new Godot.Collections.Dictionary { { "volume", 0.5 }, { "device", "Speakers (USB)" } };
string text = Ini.Stringify(new Godot.Collections.Dictionary { { "audio", audio } }, new SerializerOptions { IniPlainValues = true });
```

**C++ (GDExtension)**
```cpp
Dictionary audio;
audio["volume"] = 0.5;
audio["device"] = "Speakers (USB)";
Dictionary data;
data["audio"] = audio;
Ref<SerializerOptions> plain;
plain.instantiate();
plain->set_ini_plain_values(true);
String text = INI::stringify(data, plain);
```

### CSV

With `SerializerOptions.csv_headers` (the default), the first row names the columns and every other row becomes a `Dictionary`; without it, every row is a `PackedStringArray`. Cells always stay `String`s (`007` stays `"007"`). Quoted cells may contain the delimiter, `""` and line breaks. `CSV.parse()` and `CSV.parse_string()` take the options as well, because the delimiter and the header mode matter for reading.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.csv_delimiter = ";"
var rows := CSV.parse_string("name;level\nAnn;3\nBob;7\n", options)
print(rows[1]["level"]) # Prints 7

var text := CSV.stringify([{ "name": "Ann", "note": "a, b" }, { "name": "Bob" }])
# name,note
# Ann,"a, b"
# Bob,
```

**C#**
```csharp
var options = new SerializerOptions { CsvDelimiter = ";" };
var rows = Csv.ParseString("name;level\nAnn;3\nBob;7\n", options);
GD.Print(rows[1].AsGodotDictionary()["level"]); // Prints 7

var csv = new Csv();
if (csv.Parse("a,b\n1,\"open\n") != Error.Ok)
    GD.Print(csv.GetErrorMessage()); // Prints Line 2: the quoted cell is not closed.
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_csv_delimiter(";");
Array rows = CSV::parse_string("name;level\nAnn;3\nBob;7\n", options);
Dictionary bob = rows[1];
UtilityFunctions::print(bob["level"]); // Prints 7
```

### Resources with the format classes

`JSON.serialize()`, `XML.serialize()`, `INI.serialize()` and `CSV.serialize()` return exactly the text of `ResourceTextSerializer.serialize(resource, FORMAT_...)`, and `deserialize()` reads it back. They are shortcuts for code that works with one format; use `ResourceTextSerializer` when the format is a variable. `stringify()` writes plain data, `serialize()` writes a resource with its type marker.

**GDScript**
```gdscript
var text := XML.serialize(settings)
assert(text == ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_XML))
var copy := XML.deserialize(text) as AudioSettings
var json := JSON.serialize(settings)
var table := CSV.deserialize(csv_text, &"ItemTable") # CSV needs the type hint.
```

**C#**
```csharp
string text = Xml.Serialize(settings);
var copy = (AudioSettings)Xml.Deserialize(text);
string json = Json.Serialize(settings, new SerializerOptions { Indent = "" });
Resource table = Csv.Deserialize(csvText, "ItemTable"); // CSV needs the type hint.
```

**C++ (GDExtension)**
```cpp
String text = XML::serialize(settings);
Ref<AudioSettings> copy = XML::deserialize(text);
String json = JSON::serialize(settings);
Ref<Resource> table = CSV::deserialize(csv_text, "ItemTable"); // CSV needs the type hint.
```

## Options

Options are a [`SerializerOptions`](Class-SerializerOptions) resource: typed properties instead of a `Dictionary`, so a typo is an error, the Inspector shows them, and a set of options can be saved as a preset `.tres` (one preset can configure every format a project writes). `SerializerOptions.new()` has the class defaults. Passing `null` (the default) uses the project settings `filesystem/resources/text_formats/`, which `ResourceSaver` and `ResourceLoader` use as well. Options that a format does not use are ignored.

| Property | Default | Formats | Project setting | Meaning |
|---|---|---|---|---|
| `indent` | `"  "` | JSON, XML, YAML | `indent` | indentation of one level; `""` writes one line |
| `enums_as_names` | `true` | all | `enums_as_names` | enums as names or numbers |
| `defaults` | `null` | JSON, INI, XML, TOML, YAML | - | root values equal to this resource are not written |
| `include_type_marker` | `true` | JSON, INI, XML, TOML, YAML | - | write the class of the root (`"$type"`, XML `type`); `false` needs a `type_hint` when reading |
| `sort_keys` | `false` | JSON, INI, XML, TOML, YAML | `sort_keys` | keys in alphabetical order (small diffs); CSV columns keep the property order |
| `full_precision_floats` | `false` | all | `full_precision_floats` | exact value of 32-bit floats (`0.10000000149011612`) instead of the shortest decimal (`0.1`) |
| `csv_delimiter` | `","` | CSV | `csv_delimiter` | one character; also used when reading |
| `csv_headers` | `true` | CSV | `csv_headers` | header row with property names; `false` writes all stored columns in property order and reads by position |
| `ini_plain_values` | `false` | INI | `ini_plain_values` | values without type syntax |
| `xml_declaration` | `true` | XML | `xml_declaration` | start with `<?xml version="1.0" encoding="UTF-8"?>` |

`include_type_marker` and `defaults` have no project setting: a project-wide `include_type_marker = false` would make saved resource files unrecognizable for `ResourceLoader`. With `include_type_marker = false`, nested resources of another class than declared still keep their type; the text needs a `type_hint` to be read back. Use the same `csv_delimiter` and `csv_headers` for writing and reading.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.indent = ""
options.sort_keys = true
var compact := ResourceTextSerializer.serialize(settings, ResourceTextSerializer.FORMAT_JSON, options)

var csv := SerializerOptions.new()
csv.csv_delimiter = ";"
var list := ResourceTextSerializer.deserialize(csv_text, ResourceTextSerializer.FORMAT_CSV, &"ItemTable", csv)
```

**C#**
```csharp
var options = new SerializerOptions { Indent = "", SortKeys = true };
string compact = ResourceTextSerializer.Serialize(settings, ResourceTextSerializer.Format.Json, options);

var csv = new SerializerOptions { CsvDelimiter = ";" };
var list = ResourceTextSerializer.Deserialize(csvText, ResourceTextSerializer.Format.Csv, "ItemTable", csv);
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_indent("");
options->set_sort_keys(true);
String compact = ResourceTextSerializer::get_singleton()->serialize(settings, ResourceTextSerializer::FORMAT_JSON, options);

Ref<SerializerOptions> csv;
csv.instantiate();
csv->set_csv_delimiter(";");
Ref<Resource> list = ResourceTextSerializer::get_singleton()->deserialize(csv_text, ResourceTextSerializer::FORMAT_CSV, "ItemTable", csv);
```

A project-wide default is set with the project settings, for example `filesystem/resources/text_formats/indent` (renamed from `json_indent`; it applies to JSON and XML).

## Tables as CSV

CSV fits a resource with one typed array of flat records (each record: only simple values). A CSV file has no type marker: load it with a type hint.

**GDScript**
```gdscript
var list := BusList.new() # @export var entries: Array[AudioBus]
if ResourceTextSerializer.can_serialize(list, ResourceTextSerializer.FORMAT_CSV):
	ResourceSaver.save(list, "user://buses.csv")
var loaded := ResourceLoader.load("user://buses.csv", "BusList") as BusList
```

**C#**
```csharp
if (ResourceTextSerializer.CanSerialize(list, ResourceTextSerializer.Format.Csv))
    ResourceSaver.Save(list, "user://buses.csv");
var loaded = ResourceLoader.Load<BusList>("user://buses.csv", "BusList");
```

**C++ (GDExtension)**
```cpp
if (ResourceTextSerializer::get_singleton()->can_serialize(list, ResourceTextSerializer::FORMAT_CSV)) {
	ResourceSaver::get_singleton()->save(list, "user://buses.csv");
}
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
| enum | the name as the Inspector shows it (`SerializerOptions.enums_as_names = false` writes `5`) |
| `Color` | `<tint>#ff0000ff</tint>` (an array of floats if the hex form is not exact) |
| vectors, rects, matrices, packed number arrays | `<offset kind="array">0.5, -2.0</offset>` |
| other arrays | `<items kind="array">` with one `<item>` per element |
| nested resource, `Dictionary` | one child element per key; a key that is not an XML name: `<entry key="my key">`; empty: `kind="dictionary"` |
| `null` | `<icon kind="null"/>` |
| resource in its own file | its path: `<icon>res://icons/sword.tres</icon>` |

A nested resource has a `type` attribute only if its class differs from the declared type of the property. Text is escaped; comments and CDATA may be added by hand. Unlike JSON, XML keeps `int`, `float`, `bool` and `String` apart in `Variant` properties.

## One call per format

The same `Item` (`sword`) with each format (default options):

**`serialize(sword, FORMAT_XML)`**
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

**`serialize(sword, FORMAT_JSON)`**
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

**`serialize(sword, FORMAT_INI)`**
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

**`serialize(sword, FORMAT_TOML)`**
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

**`serialize(sword, FORMAT_YAML)`**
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

**`serialize(list, FORMAT_CSV)`** with `class_name ItemTable extends Resource` and `@export var entries: Array[Item] = [sword, potion]`:
```csv
name,count,weight,rarity,offset,code
Sword,1,0.5,Epic,"0.5, -2.0",007
Potion,3,0.5,Common,"0.0, 0.0",
```

**GDScript**
```gdscript
var list := ResourceTextSerializer.deserialize(csv_text, ResourceTextSerializer.FORMAT_CSV, &"ItemTable") # CSV needs the type hint.
```

**C#**
```csharp
var list = ResourceTextSerializer.Deserialize(csvText, ResourceTextSerializer.Format.Csv, "ItemTable"); // CSV needs the type hint.
```

**C++ (GDExtension)**
```cpp
Ref<Resource> list = ResourceTextSerializer::get_singleton()->deserialize(csv_text, ResourceTextSerializer::FORMAT_CSV, "ItemTable"); // CSV needs the type hint.
```

## Adding a format (C++ modules)

A module registers the implementation of a `ResourceTextSerializer.Format` value with two functions (the TOML and YAML modules do this for `FORMAT_TOML` and `FORMAT_YAML`; the example below is the shape of the YAML module). `register_format()` is C++ only (engine modules, not GDExtension). The formats are a fixed enum; custom formats for scripts and GDExtension (`ResourceTextFormat` with `register_custom_format()`) are planned.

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

The registry is a fixed table indexed by the `Format` value and is thread-safe. Registering a format again replaces the implementation. The write and parse functions receive the C++ struct `ResourceTextSerializer::Options`, which is filled once per call from the `SerializerOptions`.

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS, Android, iOS | ✔ | |
| Web | ✔ | Files only in `user://` (IndexedDB) and the PCK. |

## Limitations

- CSV only for one typed array of flat records, and only with a type hint when loading.
- Properties without `PROPERTY_USAGE_STORAGE` are not written. External resources are written as paths.
- Cycles (a resource that contains itself) can't be written in any text format.
- XML namespaces, DTDs and schemas are ignored; `XML.parse()` keeps prefixed names such as `svg:rect` as they are.
- `CSV` cells are always `String`s; `INI` and `CSV` keep no comments when written again.

Classes: [ResourceTextSerializer](Class-ResourceTextSerializer), [SerializerOptions](Class-SerializerOptions), [JSON](Class-JSON), [XML](Class-XML), [INI](Class-INI), [CSV](Class-CSV), [XMLWriter](Class-XMLWriter), [TOML](Class-TOML), [YAML](Class-YAML).
Issue: #5 (also #68, #73, #93)
