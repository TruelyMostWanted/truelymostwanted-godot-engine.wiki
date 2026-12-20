# JSON

> [!IMPORTANT]
> **CREATED IN:** Godot<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#73](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/73) [#456](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/456) [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810) [!518](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/518)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Godot's own helper class to create and parse JSON data. In 0.3.3 it is the class of Godot 4.8 again, with no changes.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [The way to our serializers](#the-way-to-our-serializers)<br>
3\. [Notes](#notes)<br>
4\. [Measurements](#measurements)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description

`JSON` is a `Resource` and no `TextFile`. A `.json` file loads as a `JSON` with `data` already parsed, as in Godot. `JSON.parse(text, true)` parses a text and keeps it for `get_parsed_text()`; `JSON.stringify(data, indent)` writes one. The full reference is in the [Godot documentation](https://docs.godotengine.org/en/stable/classes/class_json.html).

## The way to our serializers

`JSON` holds plain values. For typed objects, options and files with a layout use the classes of the json module:

| You want | Use |
|---|---|
| An object or a typed array as JSON text or file | [JSONSerializer](Class-JSONSerializer) with [JSONOptions](Class-JSONOptions) |
| Typed objects from JSON text or file | [JSONDeserializer](Class-JSONDeserializer) |
| A large file record by record | `JSONReader`, `JSONWriter` |
| Check JSON while typing | [JSONEdit](Class-JSONEdit) |
| Reformat a text | [JSONFormatter](Class-JSONFormatter) |
| Other formats as resources with `text` and a read-only `data` | [CSV](Class-CSV), [INI](Class-INI), [XML](Class-XML), [YAML](Class-YAML), [TOML](Class-TOML) |

## Notes

- **No `TextFile` members:** `load()`, `save()`, `get_text()`, `set_text()`, `has_text()`, `get_error_column()` do not exist. Use `ResourceSaver.save()` to write a `.json` file.
- **Layout of a saved file:** a `.json` saved from data uses tabs; a `JSON` without data saves `null`. An empty text gives Godot's message.
- **Errors:** `get_error_message()` keeps the old message after a later good `parse()`: check the returned `Error`. `changed` is not emitted by `parse()`.
- **Scenes:** a `JSON` inside a `.tscn` or `.tres` gives no warning. "New JSON" in the Inspector makes a built-in resource without asking for a file.
- **C#:** the argument of `Json.Parse()` is `jsonText`.
- **Export:** a `.json` file is exported like the other data files.

See [Migrate From 0.3.2 To 0.3.3](Migrate-From-0.3.2-To-0.3.3).

## Measurements

No measurement: the class is Godot's. The numbers of the json module are on the pages of its classes.

## Example
**GDScript**

```gdscript
var json := JSON.new()
if json.parse('{"hp": 120}', true) == OK:
	print(json.data["hp"]) # Prints 120.0
else:
	print("Line %d: %s" % [json.get_error_line(), json.get_error_message()])
var text := JSON.stringify({"hp": 120}, "\t")
```

**C#**

```csharp
var json = new Json();
if (json.Parse("{\"hp\": 120}", true) == Error.Ok)
{
    GD.Print(json.Data.AsGodotDictionary()["hp"]); // Prints 120
}
else
{
    GD.Print($"Line {json.GetErrorLine()}: {json.GetErrorMessage()}");
}
string text = Json.Stringify(new Godot.Collections.Dictionary { ["hp"] = 120 }, "\t");
```

**C++ (GDExtension)**

```cpp
Ref<JSON> json;
json.instantiate();
if (json->parse("{\"hp\": 120}", true) == OK) {
	UtilityFunctions::print(Dictionary(json->get_data())["hp"]); // Prints 120
}
String text = JSON::stringify(Dictionary(), "\t");
```

## Guides

- [Data File Inspector](Data-File-Inspector)
- [Files, formats and loading](Files-Formats-And-Loading)
- [Migrate From 0.3.2 To 0.3.3](Migrate-From-0.3.2-To-0.3.3)

