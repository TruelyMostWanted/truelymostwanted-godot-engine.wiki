# Text Files

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#609](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/609) [!622](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/622)

*Related: [Text Serialization](Text-Serialization), [JSON](JSON), [INI](INI), [CSV](CSV), [XML](XML), [TOML](TOML), [YAML](YAML), [Platforms](#platforms).*

Read and write plain text files such as `.txt`, `.log` and `.cfg` as resources, and load a data file as a resource with its text and its values.

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [The classes](#the-classes)<br>
3\. [Use it](#use-it)<br>
4\. [Rules](#rules)<br>
5\. [Large texts in the script editor](#large-texts-in-the-script-editor)<br>
6\. [Platforms](#platforms)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it
- `load("res://notes.txt")` gives a `TextFile`; the script editor opens it as text.
- `load("res://levels.toml")` gives a `TOML`, and likewise `.ini`, `.csv`, `.tsv`, `.xml`, `.yaml`, `.yml`. `.json` is Godot's `JSON`.
- The Inspector shows a read-only preview of a data file ([Data Docks](Data-Docks)).

## The classes
- `TextFile` (a `Resource`): the text as it is. `get_text()`, `set_text()`, `load(path)`, `save(path)`, `get_error_message()`, `get_error_line()`, `get_error_column()`.
- `INI`, `CSV`, `XML`, `YAML`, `TOML`: each extends `TextFile`, one class per format, no shared class. `text` is the truth; `data` is a read-only view of it, built when the text is set.
- `JSON` is Godot's class again: a `Resource` that is no `TextFile`.
- `.cfg` loads as a `TextFile` with its text. `ConfigFile` reads its values.
- A field typed `TOML` accepts only TOML files: `load("a.yaml") as TOML` is `null`.

| Class | Extensions | `data` |
|---|---|---|
| `TextFile` | `.txt`, `.log`, `.cfg` | none |
| `INI` | `.ini` | `Dictionary`, values are text |
| `CSV` | `.csv`, `.tsv` | `Array` of `Dictionary`, one per line |
| `XML` | `.xml` | the element tree as `Dictionary` |
| `YAML` | `.yaml`, `.yml` | the first document |
| `TOML` | `.toml` | `Dictionary` |

## Use it
**GDScript**
```gdscript
var log := TextFile.new()
log.set_text("started\n")
log.save("user://run.log")

var config := TOML.new()
if config.load("user://server.toml") != OK:
	print(config.get_error_message(), " at line ", config.get_error_line())
else:
	print(config.data["server"]["port"])
```

**C#**
```csharp
var log = new TextFile();
log.SetText("started\n");
log.Save("user://run.log");

var config = new Toml();
if (config.Load("user://server.toml") != Error.Ok)
{
    GD.Print(config.GetErrorMessage(), " at line ", config.GetErrorLine());
}
```

**C++ (GDExtension)** (not compiled yet; the calls are the bound ones)
```cpp
Ref<TextFile> log;
log.instantiate();
log->set_text("started\n");
log->save("user://run.log");
```

## Rules
- Changing a value: take a deep copy of `data`, change it and write it with the serializer of the format ([Text Serialization](Text-Serialization)). The comments of the old text are lost; setting `text` keeps them.
- A file that is not valid: in a game `load()` prints the error with its line and gives `null`; the editor gives the resource with its error, so the file can be repaired.
- A UTF-8 byte order mark is kept on save. A file that is not UTF-8 gives an error; `save()` refuses a file that `load()` could not read.
- Text files are never stored inside a `.tres` or `.res`; a scene saves only the path.
- `ResourceSaver.save()` of a data file writes its text. It no longer writes your resources into these formats: use the serializers.
- Export: "Export all resources" packs `.ini`, `.csv`, `.tsv`, `.xml`, `.yaml`, `.yml`, `.toml` and `.json` files. Private files go into the exclude filter of the preset. `override.cfg` and `export_presets.cfg` are never packed.

## Large texts in the script editor
- A text of 2000 lines or more without line wrapping lays out a line when it is read, not all at once. A file of 100,002 lines (8.8 MB) opens in the Script tab in 6.9 s instead of 20.3 s (a start without the file: 5.2 s).

## Platforms
All platforms use the same classes. On the web there are no threads: a file is parsed on `load()` in the frame. A running game keeps the text as UTF-8 bytes.

## Measurements
Windows 11, AMD Ryzen 9 9900X, editor build (`target=editor`, mono, no `dev_build`), 10 MiB file, median of 5. `load()` time and memory after `load()` with the text kept as UTF-8 (0.3.2 baseline in the Expected column):

| Class | `load()` Expected | Measured | Memory Expected (baseline plus 10.5 MB text) | Measured |
|---|---|---|---|---|
| TOML | 289 ms | 271 ms | 155 MB | 158 MB |
| YAML | 410 ms | 346 ms | 175 MB | 179 MB |
| INI | 1162 ms | 731 ms | 188 MB | 212 MB |
| CSV | 580 ms | 369 ms | 102 MB plus the dictionaries | 200 MB |
| XML | 822 ms | 833 ms | 509 MB | 534 MB |

Opening a text of 100,002 lines in the Script tab (development PC, Windows 11, RTX 3080, editor build, windowed, median of 3):

| Case | Expected | Before | Measured |
|---|---|---|---|
| Extra start time with the file | about 2 s | 15.1 s | 1.7 s |
