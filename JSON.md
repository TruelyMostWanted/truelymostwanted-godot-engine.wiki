# JSON

JSON is the format for data that other programs read too: web services, editors, build tools. A `.json` file loads as Godot's `JSON` resource, as in upstream Godot. This engine adds live errors in the script editor and saves and loads any `Resource` of yours as JSON. For the other text formats, see [Text Serialization](Text-Serialization); to check a file against a list of fields, see [Data Schemas](Data-Schemas).

To follow along, open the folder [`json`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/json) of the test project: `resources/enemies.json` and `enemies_schema.tres` are the file and schema of this page, and `scenes/example_gd.tscn` runs the snippets below.

<!-- toc -->
**Contents**

1\. [In the editor](#in-the-editor)<br>
2\. [The data](#the-data)<br>
3\. [The file](#the-file)<br>
4\. [Using the API](#using-the-api)<br>
5\. [Load enemies from a web service](#load-enemies-from-a-web-service)<br>
6\. [Save your own resource as JSON](#save-your-own-resource-as-json)<br>
7\. [Edits keep the text](#edits-keep-the-text)<br>
8\. [Further](#further)
<!-- /toc -->

## In the editor

Double-click `enemies.json` in the FileSystem dock: it opens in the script editor with JSON highlighting. Parse errors, and the issues of a [data schema](Data-Schemas) listed for the file, are checked while you type; the lines are marked and the status line shows the first message.

![enemies.json in the script editor: an enemies array with two objects and a boss key set to null](images/JSON/text-json.png)

Select the file once instead, and the Inspector shows the format and the row count, `JSON: 2 rows` (one per top-level entry), and the parse status. Every JSON number is a `float`: `hp` shows as `12.0`. Browse the data in the [Data Tree dock](Data-Docks). More in [Data File Inspector](Data-File-Inspector).

A file that does not parse shows the error with its line in red; double-click it to open the line in the script editor.

## The data

`JSON` is Godot's class: `data` holds the parsed value (`Dictionary`, `Array`, `String`, `float`, `bool` or `null`). It is not a [TextDataFile](Class-TextDataFile) like INI, CSV, XML, TOML and YAML, so it has no `validate()`; check its `data` with `DataTableSchema.validate()` instead. In C#, the class is called `Json`.

The engine adds `JSON.serialize()` and `JSON.deserialize()` for resources, and a loader and saver for `.json` files that start with a `"$type"` key.

## The file

The `enemies.json` of this page:

```json
{
	"enemies": [
		{ "name": "Slime", "hp": 12, "speed": 1.5, "drops": ["gel"] },
		{ "name": "Bat", "hp": 6, "speed": 4.0, "flying": true }
	],
	"boss": null
}
```

## Using the API

`load()` returns the `JSON` resource; `JSON.parse_string()` parses text you already have. Use a `JSON` instance when you need the error.

**GDScript**
```gdscript
var file := load("res://json/resources/enemies.json") as JSON
for enemy in file.data["enemies"]:
	print(enemy["name"], " ", int(enemy["hp"])) # Slime 12, Bat 6

var json := JSON.new()
if json.parse('{"name": ') != OK:
	print(json.get_error_line(), ": ", json.get_error_message()) # 0: Expected value, got 'EOF'
```

**C#**
```csharp
var file = GD.Load<Json>("res://json/resources/enemies.json");
foreach (var enemy in file.Data.AsGodotDictionary()["enemies"].AsGodotArray())
{
    var e = enemy.AsGodotDictionary();
    GD.Print(e["name"], " ", (int)e["hp"].AsDouble()); // Slime 12, Bat 6
}

var json = new Json();
if (json.Parse("{\"name\": ") != Error.Ok)
    GD.Print(json.GetErrorLine(), ": ", json.GetErrorMessage());
```

**C++ (GDExtension)**
```cpp
Ref<JSON> file = ResourceLoader::get_singleton()->load("res://json/resources/enemies.json");
Dictionary data = file->get_data();
Array enemies = data["enemies"];
for (int i = 0; i < enemies.size(); i++) {
	Dictionary enemy = enemies[i];
	UtilityFunctions::print(enemy["name"], " ", int(enemy["hp"]));
}
```

## Load enemies from a web service

The same file can come from a server: parse the body of an `HTTPRequest` and check it with the schema you use for the shipped file, before the game trusts it.

**GDScript**
```gdscript
func _on_request_completed(_result: int, code: int, _headers: PackedStringArray, body: PackedByteArray) -> void:
	var data = JSON.parse_string(body.get_string_from_utf8())
	if code != 200 or data == null:
		return
	var schema := load("res://json/resources/enemies_schema.tres") as DataTableSchema
	var check := schema.validate(data)
	if not check.is_valid():
		push_warning(check.get_issue_message(0))
		return
	spawn_enemies(data["enemies"])
```

**C#**
```csharp
private void OnRequestCompleted(long result, long code, string[] headers, byte[] body)
{
    Variant data = Json.ParseString(body.GetStringFromUtf8());
    if (code != 200 || data.VariantType == Variant.Type.Nil)
        return;
    var schema = GD.Load<DataTableSchema>("res://json/resources/enemies_schema.tres");
    DataTableValidation check = schema.Validate(data);
    if (!check.IsValid())
    {
        GD.PushWarning(check.GetIssueMessage(0));
        return;
    }
    SpawnEnemies(data.AsGodotDictionary()["enemies"].AsGodotArray());
}
```

**C++ (GDExtension)**
```cpp
void EnemyLoader::_on_request_completed(int p_result, int p_code, const PackedStringArray &p_headers, const PackedByteArray &p_body) {
	Variant data = JSON::parse_string(p_body.get_string_from_utf8());
	if (p_code != 200 || data.get_type() == Variant::NIL) {
		return;
	}
	Ref<DataTableSchema> schema = ResourceLoader::get_singleton()->load("res://json/resources/enemies_schema.tres");
	Ref<DataTableValidation> check = schema->validate(data);
	if (!check->is_valid()) {
		UtilityFunctions::push_warning(check->get_issue_message(0));
		return;
	}
	spawn_enemies(Dictionary(data)["enemies"]);
}
```

`int` fields of a schema accept JSON floats without a fraction, so `"hp": 12` passes. How to build `enemies_schema.tres` is in [Data Schemas](Data-Schemas); to get the text line of each issue, call `check.resolve_lines(text)`.

## Save your own resource as JSON

`JSON.serialize()` writes the stored properties of a resource as one JSON object, with the class name under `"$type"`; `JSON.deserialize()` creates the resource again. `ResourceSaver` and `ResourceLoader` do the same for `.json` files.

**GDScript**
```gdscript
ResourceSaver.save(sword, "user://sword.json") # sword is an Item (class_name Item extends Resource)
var loaded := load("user://sword.json") as Item

var text := JSON.serialize(sword)
var copy := JSON.deserialize(text) as Item
```

**C#**
```csharp
ResourceSaver.Save(sword, "user://sword.json");
var loaded = GD.Load<Item>("user://sword.json");

string text = Json.Serialize(sword);
var copy = (Item)Json.Deserialize(text);
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(sword, "user://sword.json");
Ref<Item> loaded = ResourceLoader::get_singleton()->load("user://sword.json");

String text = JSON::serialize(sword);
Ref<Item> copy = JSON::deserialize(text);
```

`user://sword.json` (the `Item` class is in [Text Serialization](Text-Serialization#compare-the-formats)):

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

A hand-written file needs only the values that differ from the defaults. Without `"$type"`, it loads as Godot's `JSON` resource; name the class to get yours: `ResourceLoader.load("res://items/shield.json", "Item")`. With [SerializerOptions](Class-SerializerOptions) `indent = ""` and `sort_keys = true`, `JSON.serialize(sword, options)` writes one sorted line, which keeps diffs in version control small.

## Edits keep the text

Edits to a `.json` file in the Data Tree or Data Tables dock keep the file's text: the key order, spacing and number spelling of everything you did not touch stay. The rules and the fallback for files over 4 MiB are in [Data docks](Data-Docks#edits-keep-the-text-of-the-file). This is editor behaviour; scripts need no code for it.

## Further

- **Limits:** no comments. A `Variant` property can't tell `int` from `float` after a round trip; typed properties are converted (XML and YAML keep the difference).
- **Platforms:** all, including the Web export. `res://` is read-only in exported games; save to `user://` (IndexedDB on the Web).
- **Related:** [HTTP Requests](HTTP-Requests), [Data Schemas](Data-Schemas), [YAML](YAML) (the same tree, easier to write by hand), [Text Serialization](Text-Serialization).
- Class reference: [JSON](Class-JSON), [SerializerOptions](Class-SerializerOptions), [ResourceTextSerializer](Class-ResourceTextSerializer), [DataTableSchema](Class-DataTableSchema).
- Test project: [`json`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/json)

Issues: #5, #68, #73, #278, #577
