# INI

INI is the format for flat settings that people edit: `[section]` headers and `key=value` lines, with `;` or `#` comments. It is what `ConfigFile` reads, but `INI` also works for any `Resource` and can write values in a plain form for other programs. It is built into the engine; the enum value is `ResourceTextSerializer.FORMAT_INI`, options are a [`SerializerOptions`](Class-SerializerOptions) resource.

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

**GDScript**
```gdscript
ResourceSaver.save(item, "user://item.ini") # the extension selects INI
var loaded := ResourceLoader.load("user://item.ini") as Item

var text := INI.serialize(item)
var copy := INI.deserialize(text) as Item
```

**C#**
```csharp
ResourceSaver.Save(item, "user://item.ini");
var loaded = ResourceLoader.Load<Item>("user://item.ini");

string text = Ini.Serialize(item);
var copy = (Item)Ini.Deserialize(text);
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(item, "user://item.ini");
Ref<Item> loaded = ResourceLoader::get_singleton()->load("user://item.ini");

String text = INI::serialize(item);
Ref<Item> copy = INI::deserialize(text);
```

## Plain data: parse and stringify

The data is a `Dictionary` of sections; each section is a `Dictionary` of keys. Keys before the first header are in the section `""`. Step by step: (1) `parse()` returns `OK` or a parse error with its line, (2) `get_data()` gives the sections, (3) `INI.stringify(data, options)` writes them again.

**GDScript**
```gdscript
var ini := INI.new()
if ini.parse("version=2\n[video]\nsize=Vector2i(1280, 720)\n") == OK:
	print(ini.get_data()[""]["version"]) # Prints 2
	print(ini.get_data()["video"]["size"]) # Prints (1280, 720)
else:
	print(ini.get_error_line(), ": ", ini.get_error_message())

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

Values are read in Godot's `Variant` syntax (`size=Vector2i(1280, 720)`) or as plain text; text that is neither a number, a boolean, `null` nor Godot syntax stays a `String`. A section that appears twice is merged. Errors: a header without `]` and a line without `=`.

## Resources: serialize and deserialize

`INI.serialize(resource, options)` writes one section per resource (`[root]`, `[root/main]`, `[root/entries/0]`); `INI.deserialize(text, type_hint, options)` reads it back. Both give exactly what `ResourceSaver`/`ResourceLoader` use for `.ini` files; `ResourceTextSerializer` with `FORMAT_INI` is the same call.

## The file that is written

For `Item` with default options:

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

A hand-written file may contain only the keys that differ, under `[root]`. Without `$type`, load with a hint: `ResourceLoader.load(path, "Item")`.

## Options

| Option | Effect on INI |
|---|---|
| `ini_plain_values` | `true` writes values without type syntax so other tools can read them; reading understands both |
| `sort_keys` | sections and keys in alphabetical order |
| `enums_as_names`, `include_type_marker`, `defaults`, `full_precision_floats` | as for every format |

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.ini_plain_values = true
var text := INI.serialize(item, options)
```

**C#**
```csharp
string text = Ini.Serialize(item, new SerializerOptions { IniPlainValues = true });
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_ini_plain_values(true);
String text = INI::serialize(item, options);
```

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS, Android, iOS | ✔ | |
| Web | ✔ | Files only in `user://` (IndexedDB) and the PCK. |

## Limitations

- Two levels only (section, key); deeper trees become many sections such as `[root/entries/0]`.
- Comments are skipped when reading and lost when written again.
- With plain values the type of a value is guessed when reading; a text that looks like a number needs quotes to stay a `String`.

Overview of all formats: [Text Serialization](Text-Serialization). Classes: [INI](Class-INI), [ResourceTextSerializer](Class-ResourceTextSerializer), [SerializerOptions](Class-SerializerOptions).
Issue: #5 (also #73)
