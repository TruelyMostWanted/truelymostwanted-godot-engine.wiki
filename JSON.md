# JSON

JSON is the format for data that other programs read as well: web services, editors, tools. It has no comments and no references, but every language can read it. In this engine JSON works on two levels: **plain data** with Godot's own `JSON.parse_string()` and `JSON.stringify()`, and **resources** with `JSON.serialize()` and `JSON.deserialize()`. The enum value is `ResourceTextSerializer.FORMAT_JSON`; options are a [`SerializerOptions`](Class-SerializerOptions) resource. JSON is built into the engine; no module is needed.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Plain data: parse and stringify](#plain-data-parse-and-stringify)<br>
3\. [Resources: serialize and deserialize](#resources-serialize-and-deserialize)<br>
4\. [The file that is written](#the-file-that-is-written)<br>
5\. [Options](#options)<br>
6\. [Platforms](#platforms)<br>
7\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

Step by step: (1) save a resource with `ResourceSaver` (the extension `.json` selects the format), (2) load it with `ResourceLoader`, (3) or do the same with strings through `JSON.serialize()`.

**GDScript**
```gdscript
var item := Item.new()
item.name = "Sword"
ResourceSaver.save(item, "user://item.json")
var loaded := ResourceLoader.load("user://item.json") as Item

var text := JSON.serialize(item)
var copy := JSON.deserialize(text) as Item
```

**C#**
```csharp
var item = new Item { Name = "Sword" };
ResourceSaver.Save(item, "user://item.json");
var loaded = ResourceLoader.Load<Item>("user://item.json");

string text = Json.Serialize(item);
var copy = (Item)Json.Deserialize(text);
```

**C++ (GDExtension)**
```cpp
Ref<Item> item;
item.instantiate();
ResourceSaver::get_singleton()->save(item, "user://item.json");
Ref<Item> loaded = ResourceLoader::get_singleton()->load("user://item.json");

String text = JSON::serialize(item);
Ref<Item> copy = JSON::deserialize(text);
```

In C# the class is called `Json`.

## Plain data: parse and stringify

Use these for any JSON text that is not a resource, for example a web response. They return `Variant`s (`Dictionary`, `Array`, `String`, `float`, `bool`, `null`); JSON numbers are read as `float`.

**GDScript**
```gdscript
var data = JSON.parse_string('{"name": "Ann", "level": 3}')
print(data["name"]) # Prints Ann

var json := JSON.new()
if json.parse("{\"name\": ") != OK:
	print(json.get_error_message(), " at line ", json.get_error_line())

var line := JSON.stringify({ "name": "Ann", "level": 3 }, "", true) # indent "", sort_keys true
# {"level":3,"name":"Ann"}
```

**C#**
```csharp
var data = Json.ParseString("{\"name\": \"Ann\", \"level\": 3}").AsGodotDictionary();
GD.Print(data["name"]); // Prints Ann

var json = new Json();
if (json.Parse("{\"name\": ") != Error.Ok)
    GD.Print(json.GetErrorMessage(), " at line ", json.GetErrorLine());

string line = Json.Stringify(data, "", true); // {"level":3,"name":"Ann"}
```

**C++ (GDExtension)**
```cpp
Variant data = JSON::parse_string("{\"name\": \"Ann\", \"level\": 3}");
String line = JSON::stringify(data, "", true);
```

| | Plain data | Resources |
|---|---|---|
| Read | `JSON.parse_string(text)` or `parse()` + `get_data()` | `JSON.deserialize(text, type_hint = "", options = null)` |
| Write | `JSON.stringify(data, indent, sort_keys, ...)` | `JSON.serialize(resource, options = null)` |
| Options | arguments of the call | a `SerializerOptions` resource |
| Result | `Variant` | `Resource` |

`stringify()` does not know resources: it would write an `Object` as its string form. For resources always use `serialize()`.

## Resources: serialize and deserialize

`serialize()` writes the stored properties (`PROPERTY_USAGE_STORAGE`) of a resource, with the class name under `"$type"`. `deserialize()` creates the resource again; the class comes from `"$type"`, or from the `type_hint` when the text has no marker. `JSON.serialize(res)` returns exactly the text `ResourceSaver` writes into a `.json` file, and `ResourceTextSerializer.serialize(res, FORMAT_JSON)` is the same call for code where the format is a variable.

## The file that is written

For `Item` (`name`, `count`, `weight`, enum `rarity`, `offset`, `code`) with default options:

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

Enums are written by name, vectors as arrays, sub-resources as nested objects. A hand-written file may contain only what differs from the defaults. A plain `.json` file without `"$type"` still loads as the engine's `JSON` resource (as in Godot); to load it as your class, pass the hint: `ResourceLoader.load(path, "Item")`.

## Options

| Option | Effect on JSON |
|---|---|
| `indent` | `"  "` by default; `""` writes one line |
| `sort_keys` | keys in alphabetical order (small diffs in version control) |
| `enums_as_names` | `"Epic"` or `5` |
| `include_type_marker` | `false` omits `"$type"`; reading then needs a `type_hint` |
| `defaults` | root values equal to this resource are not written |
| `full_precision_floats` | `0.10000000149011612` instead of `0.1` |

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.indent = ""
options.sort_keys = true
var line := JSON.serialize(item, options)
var same := ResourceTextSerializer.serialize(item, ResourceTextSerializer.FORMAT_JSON, options)
```

**C#**
```csharp
var options = new SerializerOptions { Indent = "", SortKeys = true };
string line = Json.Serialize(item, options);
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_indent("");
options->set_sort_keys(true);
String line = JSON::serialize(item, options);
```

`null` (the default) uses the project settings `filesystem/resources/text_formats/`.

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS, Android, iOS | ✔ | |
| Web | ✔ | Files only in `user://` (IndexedDB) and the PCK. |

## Limitations

- No comments; JSON does not tell `int` from `float` in `Variant` properties (typed properties are converted). XML and YAML keep the difference.
- Cycles (a resource that contains itself) can't be written.
- The whole text is held in memory.

Overview of all formats: [Text Serialization](Text-Serialization). Classes: [JSON](Class-JSON), [ResourceTextSerializer](Class-ResourceTextSerializer), [SerializerOptions](Class-SerializerOptions).
Issue: #5 (also #68, #73)
