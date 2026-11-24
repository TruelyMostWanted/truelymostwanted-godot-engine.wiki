# INI

INI is the format for flat settings that people edit by hand: `[section]` headers, `key=value` lines and `;` or `#` comments. The class `INI` reads and writes any INI text as plain data, and saves any `Resource` as an `.ini` file. It reads what `ConfigFile` writes, and can also write plain values that other programs understand.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Save a resource as INI](#save-a-resource-as-ini)<br>
3\. [Read an INI file](#read-an-ini-file)<br>
4\. [Write values other programs can read](#write-values-other-programs-can-read)<br>
5\. [Reference](#reference)<br>
6\. [Platforms](#platforms)<br>
7\. [Limitations](#limitations)
<!-- /toc -->

## How it works

The data is a `Dictionary` of sections, and each section is a `Dictionary` of keys; keys before the first header are in the section `""`. Values are written in Godot's `Variant` syntax, like `ConfigFile` does (`size=Vector2i(1280, 720)`). A resource becomes one section per resource: `[root]`, then `[root/audio]` for a nested resource or `[root/entries/0]` for an array element. In C#, the class is called `Ini`.

Full API: [INI](Class-INI), [SerializerOptions](Class-SerializerOptions), [ResourceTextSerializer](Class-ResourceTextSerializer). All formats: [Text Serialization](Text-Serialization).

## Save a resource as INI

**GDScript**
```gdscript
ResourceSaver.save(sword, "user://sword.ini")
var loaded := load("user://sword.ini") as Item

var text := INI.serialize(sword)
var copy := INI.deserialize(text) as Item
```

**C#**
```csharp
ResourceSaver.Save(sword, "user://sword.ini");
var loaded = GD.Load<Item>("user://sword.ini");

string text = Ini.Serialize(sword);
var copy = (Item)Ini.Deserialize(text);
```

**C++ (GDExtension)**
```cpp
ResourceSaver::get_singleton()->save(sword, "user://sword.ini");
Ref<Item> loaded = ResourceLoader::get_singleton()->load("user://sword.ini");

String text = INI::serialize(sword);
Ref<Item> copy = INI::deserialize(text);
```

`user://sword.ini` (the `Item` class is shown in [Text Serialization](Text-Serialization#compare-the-output-of-the-formats)):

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

A hand-written file needs only the keys that differ, under `[root]`. Without `$type`, load it with the class name as type hint: `ResourceLoader.load(path, "Item")`.

## Read an INI file

`parse()` returns `OK` or an error with its line; `get_data()` returns the sections.

**GDScript**
```gdscript
var ini := INI.new()
if ini.parse("version=2\n[video]\nsize=Vector2i(1280, 720)\n") == OK:
	print(ini.get_data()[""]["version"]) # Prints 2
	print(ini.get_data()["video"]["size"]) # Prints (1280, 720)
else:
	print(ini.get_error_message())
```

**C#**
```csharp
var ini = new Ini();
if (ini.Parse("version=2\n[video]\nsize=Vector2i(1280, 720)\n") == Error.Ok)
{
    GD.Print(ini.GetData()["video"].AsGodotDictionary()["size"]); // Prints (1280, 720)
}
else
{
    GD.Print(ini.GetErrorMessage());
}
```

**C++ (GDExtension)**
```cpp
Ref<INI> ini;
ini.instantiate();
if (ini->parse("version=2\n[video]\nsize=Vector2i(1280, 720)\n") == OK) {
	Dictionary video = ini->get_data()["video"];
	UtilityFunctions::print(video["size"]); // Prints (1280, 720)
} else {
	UtilityFunctions::print(ini->get_error_message());
}
```

For the text `[video` (no closing bracket), `get_error_message()` returns `Line 1: ']' expected.` A section that appears twice is merged.

## Write values other programs can read

Set `ini_plain_values` to write values without Godot syntax. Reading understands both forms; text that is not a number, a boolean, `null` or Godot syntax stays a `String`.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.ini_plain_values = true
print(INI.stringify({ "audio": { "volume": 0.5, "device": "Speakers (USB)" } }, options))
```

**C#**
```csharp
var audio = new Godot.Collections.Dictionary { { "volume", 0.5 }, { "device", "Speakers (USB)" } };
var data = new Godot.Collections.Dictionary { { "audio", audio } };
GD.Print(Ini.Stringify(data, new SerializerOptions { IniPlainValues = true }));
```

**C++ (GDExtension)**
```cpp
Dictionary audio;
audio["volume"] = 0.5;
audio["device"] = "Speakers (USB)";
Dictionary data;
data["audio"] = audio;
Ref<SerializerOptions> options;
options.instantiate();
options->set_ini_plain_values(true);
UtilityFunctions::print(INI::stringify(data, options));
```

Output:

```ini
[audio]
volume=0.5
device=Speakers (USB)
```

The same option works for resources: `INI.serialize(sword, options)` writes `name=Sword` and `offset=0.5, -2.0`, but keeps `code="007"` quoted, because without quotes it would be read back as a number.

## Reference

| Call | Does |
|---|---|
| `serialize(resource, options)` | Resource to text. |
| `deserialize(text, type_hint, options)` | Text to resource; `type_hint` names the class if there is no `$type`. |
| `parse_string(text)` | Static: text to `Dictionary` of sections. |
| `stringify(data, options)` | Static: sections to text. |
| `parse(text)` | Instance: returns `OK` or an error; then `get_data()`, `get_error_line()`, `get_error_message()`. |

`options` is a [SerializerOptions](Class-SerializerOptions); `null` uses the project settings under `filesystem/resources/text_formats/`.

## Platforms

All platforms. On the Web, files can be written only to `user://` (IndexedDB); `res://` files come from the PCK.

## Limitations

- Two levels only (section and key); deeper data becomes many sections such as `[root/entries/0]`.
- Comments are skipped when reading and lost when the file is written again.

Issues: #5, #73
