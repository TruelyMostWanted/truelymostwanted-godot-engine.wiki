# JSON

JSON is the format for data that other programs read too: web services, editors, build tools. This engine saves and loads any `Resource` as JSON, next to Godot's own `JSON.parse_string()` and `JSON.stringify()` for plain data.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Save a resource as JSON](#save-a-resource-as-json)<br>
3\. [Load a hand-written JSON file](#load-a-hand-written-json-file)<br>
4\. [Read a web response](#read-a-web-response)<br>
5\. [Write compact, sorted JSON](#write-compact-sorted-json)<br>
6\. [Reference](#reference)<br>
7\. [Platforms](#platforms)<br>
8\. [Limitations](#limitations)
<!-- /toc -->

## How it works

`JSON.serialize()` writes the stored properties of a resource as one JSON object, with the class name under `"$type"`; `JSON.deserialize()` creates the resource again. `ResourceSaver` and `ResourceLoader` do the same for files ending in `.json`. `JSON.stringify()` is still the call for plain `Dictionary` and `Array` data; it doesn't know resources. In C#, the class is called `Json`.

Full API: [JSON](Class-JSON), [SerializerOptions](Class-SerializerOptions), [ResourceTextSerializer](Class-ResourceTextSerializer). All formats: [Text Serialization](Text-Serialization).

## Save a resource as JSON

**GDScript**
```gdscript
var sword := Item.new()
sword.name = "Sword"
ResourceSaver.save(sword, "user://sword.json")
var loaded := load("user://sword.json") as Item

var text := JSON.serialize(sword)
var copy := JSON.deserialize(text) as Item
```

**C#**
```csharp
var sword = new Item { Name = "Sword" };
ResourceSaver.Save(sword, "user://sword.json");
var loaded = GD.Load<Item>("user://sword.json");

string text = Json.Serialize(sword);
var copy = (Item)Json.Deserialize(text);
```

**C++ (GDExtension)**
```cpp
Ref<Item> sword;
sword.instantiate();
sword->set_name("Sword");
ResourceSaver::get_singleton()->save(sword, "user://sword.json");
Ref<Item> loaded = ResourceLoader::get_singleton()->load("user://sword.json");

String text = JSON::serialize(sword);
Ref<Item> copy = JSON::deserialize(text);
```

`user://sword.json` (the `Item` class is shown in [Text Serialization](Text-Serialization#compare-the-output-of-the-formats)):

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

## Load a hand-written JSON file

A file needs only the values that differ from the defaults. Without `"$type"`, name the class when loading; otherwise the file loads as Godot's `JSON` resource, as in upstream Godot.

```json
{ "name": "Shield", "rarity": "Rare" }
```

**GDScript**
```gdscript
var shield := ResourceLoader.load("res://items/shield.json", "Item") as Item
```

**C#**
```csharp
var shield = ResourceLoader.Load<Item>("res://items/shield.json", "Item");
```

**C++ (GDExtension)**
```cpp
Ref<Item> shield = ResourceLoader::get_singleton()->load("res://items/shield.json", "Item");
```

## Read a web response

For JSON that is not a resource, use Godot's plain-data calls. They return `Dictionary`, `Array`, `String`, `float`, `bool` or `null`; every JSON number becomes a `float`. Use a `JSON` instance when you need the error message.

**GDScript**
```gdscript
var data = JSON.parse_string('{"name": "Ann", "level": 3}')
print(data["name"]) # Prints Ann

var json := JSON.new()
if json.parse('{"name": ') != OK:
	print(json.get_error_message()) # Prints Expected value, got 'EOF'
```

**C#**
```csharp
var data = Json.ParseString("{\"name\": \"Ann\", \"level\": 3}").AsGodotDictionary();
GD.Print(data["name"]); // Prints Ann

var json = new Json();
if (json.Parse("{\"name\": ") != Error.Ok)
{
    GD.Print(json.GetErrorMessage()); // Prints Expected value, got 'EOF'
}
```

**C++ (GDExtension)**
```cpp
Dictionary data = JSON::parse_string("{\"name\": \"Ann\", \"level\": 3}");
UtilityFunctions::print(data["name"]); // Prints Ann
```

## Write compact, sorted JSON

Sorted keys keep diffs in version control small; an empty indent writes one line.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.indent = ""
options.sort_keys = true
print(JSON.serialize(sword, options))
```

**C#**
```csharp
GD.Print(Json.Serialize(sword, new SerializerOptions { Indent = "", SortKeys = true }));
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_indent("");
options->set_sort_keys(true);
UtilityFunctions::print(JSON::serialize(sword, options));
```

Output:

```json
{"$format_version":1,"$type":"Item","code":"007","count":1,"name":"Sword","offset":[0.5,-2.0],"rarity":"Epic","weight":0.5}
```

For plain data, the same is `JSON.stringify({ "name": "Ann", "level": 3 }, "", true)`, which returns `{"level":3,"name":"Ann"}`.

## Reference

| Call | Does |
|---|---|
| `serialize(resource, options)` | Resource to text. |
| `deserialize(text, type_hint, options)` | Text to resource; `type_hint` names the class if there is no `$type`. |
| `parse_string(json_string)` | Static: plain JSON to `Variant`. |
| `stringify(data, indent, sort_keys, full_precision)` | Static: plain data to JSON. |
| `parse(json_text, keep_text)` | Instance: returns `OK` or an error; then `data`, `get_error_line()`, `get_error_message()`. |

`options` is a [SerializerOptions](Class-SerializerOptions); `null` uses the project settings under `filesystem/resources/text_formats/`.

## Platforms

All platforms. On the Web, files can be written only to `user://` (IndexedDB); `res://` files come from the PCK.

## Limitations

- No comments.
- A `Variant` property can't tell `int` from `float` after a round trip; typed properties are converted. XML and YAML keep the difference.
- A resource that contains itself can't be written.

Issues: #5, #68, #73
