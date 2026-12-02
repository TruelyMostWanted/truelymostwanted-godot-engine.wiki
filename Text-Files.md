# Text Files

Read and write text files such as `.txt`, `.log`, `.json`, `.csv`, `.ini`, `.cfg`, `.xml`, `.yaml` and `.toml` as resources.

![A JSON file in the Data Table dock](images/Text-Files/table_json.png)

**Red thread:** pick the class by the extension, load it with `load()`, read `data` (or `get_text()` for the raw text), and `save()` it again.

<!-- toc -->
**Contents**

1\. [The class tree](#the-class-tree)<br>
2\. [Text or data](#text-or-data)<br>
3\. [Extension rule](#extension-rule)<br>
4\. [Errors](#errors)<br>
&emsp;4.1\. [Shared and cyclic resources](#shared-and-cyclic-resources)<br>
5\. [How-to: CFG settings](#how-to-cfg-settings)<br>
6\. [JSON as TextDataFile](#json-as-textdatafile)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## The class tree

- `Resource`
  - [TextFile](Class-TextFile): plain text (`.txt`, `.log`).
    - [TextDataFile](Class-TextDataFile): text that is parsed into `data`.
      - [JSON](Class-JSON), [CSV](Class-CSV), [INI](Class-INI), [CFG](Class-CFG), [XML](Class-XML), YAML, TOML.
- `ConfigFile` (`RefCounted`) is not part of the tree. It keeps its own API.

Source: `core/io/text_file.h`, `core/io/text_data_file.h`, `core/io/cfg_format.h`, `core/io/json.h`.

## Text or data

- `TextFile` keeps the text as it is. Use `get_text()` and `set_text()`.
- `TextDataFile` parses the text into `data` (a `Variant`). Use `data` to read and write values.
- `TextDataFile.get_text()` returns the kept text when it is still valid. After a change of `data`, it returns the encoded text.
- `set_text()` on a `TextDataFile` parses the text and keeps it. A parse error is in `get_error_message()`, `get_error_line()` and `get_error_column()`.

**GDScript**
```gdscript
var log := TextFile.new()
log.set_text("started\n")
log.save("user://run.log")
```

**C#**
```csharp
var log = new TextFile();
log.SetText("started\n");
log.Save("user://run.log");
```

**C++ (GDExtension)**
```cpp
Ref<TextFile> log;
log.instantiate();
log->set_text("started\n");
log->save("user://run.log");
```

## Extension rule

- Each class reads and writes only its own extensions:

| Class | Extensions |
|---|---|
| `TextFile` | `.txt`, `.log` |
| `INI` | `.ini` |
| `JSON` | `.json` |
| `CSV` | `.csv`, `.tsv` |
| `XML` | `.xml` |
| `YAML` | `.yaml`, `.yml` |
| `TOML` | `.toml` |
| `CFG` | `.cfg` |

- `ResourceSaver.save()` to another extension (also `.tres` and `.res`) returns `ERR_FILE_UNRECOGNIZED`.
- Old `.tres` and `.res` files that hold these classes still load. The loader prints one warning per file that names the file: save the class as its own file (for example `.json` or `.csv`) and reference it by path.
- No embedded copies: in the Inspector, "New" of a text file class asks for a file path first (like "New Script") and saves the file there. A scene saves only the path.

## Errors

- `load()` and `save()` return an `Error`. `OK` is success.
- After a failed `load()` or `set_text()`, read the reason:
  - `get_error_message()`: the text of the error.
  - `get_error_line()` and `get_error_column()`: the position, starting at 1.

**GDScript**
```gdscript
var cfg := CFG.new()
if cfg.load("user://settings.cfg") != OK:
	print(cfg.get_error_message(), " at line ", cfg.get_error_line())
```

**C#**
```csharp
var cfg = new CFG();
if (cfg.Load("user://settings.cfg") != Error.Ok)
{
    GD.Print(cfg.GetErrorMessage(), " at line ", cfg.GetErrorLine());
}
```

**C++ (GDExtension)**
```cpp
Ref<CFG> cfg;
cfg.instantiate();
if (cfg->load("user://settings.cfg") != OK) {
	UtilityFunctions::print(cfg->get_error_message(), " at line ", cfg->get_error_line());
}
```

### Shared and cyclic resources

- A sub-resource used twice is written twice. On load you get two separate resources, not one shared resource.
- A cycle (A points to B, B points back to A) is not written:
  - `JSON.serialize()` returns an empty text.
  - The console shows the error "contains itself (a cycle)".
- Break the cycle before you save, for example store an id instead of the resource.

## How-to: CFG settings

`CFG` is a flat `Dictionary` of `String` keys to `Variant` values, written as `key=value` lines in Godot `Variant` syntax.

- Use `set_value()`, `get_value()`, `has_key()`, `erase_key()` and `get_keys()`.
- Comments with `;` or `#` are kept while `data` does not change.
- A `[section]` line is a parse error with its line number. Sections are not supported: use [INI](Class-INI) or [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html).

**GDScript**
```gdscript
var cfg := CFG.new()
cfg.set_value("volume", 0.8)
cfg.set_value("fullscreen", true)
cfg.save("user://settings.cfg")
```

**C#**
```csharp
var cfg = new CFG();
cfg.SetValue("volume", 0.8);
cfg.SetValue("fullscreen", true);
cfg.Save("user://settings.cfg");
```

**C++ (GDExtension)**
```cpp
Ref<CFG> cfg;
cfg.instantiate();
cfg->set_value("volume", 0.8);
cfg->set_value("fullscreen", true);
cfg->save("user://settings.cfg");
```

## JSON as TextDataFile

- `JSON` is a `TextDataFile`. Its base class is `TextDataFile`, and its methods are inherited.
- `set_text()` parses the text and keeps it. `get_text()` returns the kept text, or the encoded `data` after a change.
- Godot's static methods (`stringify()`, `parse_string()`, `from_native()`, `to_native()`) are unchanged.
- The changes on the [JSON page](Class-JSON-changes) list what is new.

**GDScript**
```gdscript
var json := JSON.new()
json.load("user://save.json")
var hp: int = json.data["hp"]
```

**C#**
```csharp
var json = new Json();
json.Load("user://save.json");
long hp = (long)json.Data.AsGodotDictionary()["hp"];
```

**C++ (GDExtension)**
```cpp
Ref<JSON> json;
json.instantiate();
json->load("user://save.json");
int64_t hp = json->get_data().operator Dictionary()["hp"];
```

## Measurements

Machine: AMD Ryzen 9 9900X, Windows 11, editor build with Mono and tests, no LTO. 100,000 rows, `DataTable.load_table()`, median of 5, median of 3 runs.

| What | Expected | Measured |
|---|---|---|
| Load JSON | 54.4 ms (#597) | 57.4 ms |
| Load CSV, INI, XML, YAML, TOML | 58.0, 103.7, 78.6, 85.2, 99.9 ms (#597) | 52.3, 93.0, 69.5, 75.4, 90.3 ms |
| Lines of `ResourceTextSerializer` (cpp, formats, header, internal header) | 3327 before | 2254 |
