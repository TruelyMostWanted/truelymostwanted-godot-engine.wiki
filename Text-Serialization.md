# Text Serialization

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#5](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/5) [#68](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/68) [#73](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/73) [!57](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/57) [!58](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/58) [!92](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/92) and 4 more

*Related: [Data Mapper](Data-Mapper), [Data Layout](Data-Layout), [Property Filter](Property-Filter), [JSON](JSON), [INI](INI), [CSV](CSV), [XML](XML), [TOML](TOML), [YAML](YAML), [Migrate From 0.3.2 To 0.3.3](Migrate-From-0.3.2-To-0.3.3), [Platforms](#platforms).*

One way to write your data to a text file and read it back, the same for every format. A game has a list of quests in memory; a player edits them as CSV, a modder as YAML. The formats differ in the file only.

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [The model](#the-model)<br>
3\. [The calls](#the-calls)<br>
4\. [Formats](#formats)<br>
5\. [Options](#options)<br>
6\. [Use it](#use-it)<br>
&emsp;6.1\. [GDScript](#gdscript)<br>
&emsp;6.2\. [C#](#c)<br>
&emsp;6.3\. [C++ (GDExtension)](#c-gdextension)<br>
7\. [Platforms](#platforms)<br>
8\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it
- Every format has its own module and three kinds of class: a data file resource (`INI`, `CSV`, `XML`, `YAML`, `TOML`; `JSON` is Godot's class), a `<Format>Serializer` with a `<Format>Deserializer`, and a `<Format>Options`.
- The editor opens the files in the script editor with highlighting and live errors, and in the data docks: [Data Files: View Mode And Edit Mode](Data-Files-View-And-Edit-Mode).
- Project Settings, advanced: `data_files/mapping/*` and one group per format (`data_files/csv/*`, `json/indent`, `xml/indent`, `yaml/*`, `ini/blank_line`, `toml/blank_line`).

## The model
```mermaid
flowchart LR
    A[Your objects, resources, records] -->|DataMapper| B[Plain values: Dictionary, Array, text, numbers]
    B -->|Serializer| C[Text: JSON, INI, CSV, XML, TOML, YAML]
    C -->|Deserializer| B
    B -->|DataMapper| A
```

- `DataMapper` turns objects into plain values and back. See [Data Mapper](Data-Mapper).
- The serializer of a format writes plain values as text; the deserializer reads text as plain values or into your class.
- The text carries no type marker. The caller names the type: `JSONDeserializer.deserialize_from_file_into(path, items)`.
- One `DataLayout` names and types the columns when the class is not at hand ([Data Layout](Data-Layout)).

## The calls
The same names in every format (`JSON` shown):

| Call | What it does |
|---|---|
| `serialize(value, options)` | text |
| `serialize_to_file(path, value, options)` | writes a file |
| `deserialize(text, type, options)` | plain values, or a typed value |
| `deserialize_into(text, array, options)` | fills a typed array |
| `deserialize_from_file(path, type, options)`, `deserialize_from_file_into(path, array, options)` | the same from a file |
| `try_...` | the same, never prints; returns a `DataResult` with the error, its line and column |
| `request_...` | the same on a worker thread; where there are no threads (web) it runs at once |

## Formats

| Format | Class of the file | What `data` is | Notes |
|---|---|---|---|
| JSON | `JSON` (Godot's) | any value | comments and trailing commas accepted by the deserializer |
| INI | `INI` | `Dictionary`; every value is text; `/` and `.` nest | Godot values: use `ConfigFile` |
| CSV | `CSV` | `Array` with one `Dictionary` per line | a list of objects in a cell gets its own file |
| XML | `XML` | the element tree as `Dictionary` | read only: write with `XMLSerializer` |
| TOML | `TOML` | `Dictionary` | |
| YAML | `YAML` | the first document | several documents: `YAMLReader` |

- `data` of the file resources is read-only; `text` is the truth. A changed copy of `data` goes to the serializer; the comments of the old text are lost.
- A file that is not valid does not load in a game (`null` with the error); the editor gives the resource with its error.
- Records of big files, one at a time: `CSVReader`, `JSONReader`, `INIReader`, `XMLReader`, `TOMLReader`, `YAMLReader` and their writers.
- Binary records with a fixed size: [Binary Layout](Binary-Layout). Databases: [SQLite](SQLite).

## Options
- A call without options uses the Project Settings. `<Format>Options.new()` has the engine defaults, `create_from_project_settings()` the project values.
- `mapping` (a `DataMapperOptions`) holds enum form, color form, name case and the [selection](Property-Filter) of variables.
- The old text options `enums_as_names`, `sort_keys`, `full_precision_floats`, `csv_headers`, `ini_value_style` and `xml_declaration` are gone. The engine writes the defaults: enums as names, keys in property order, shortest floats, a header row, plain INI values, an XML declaration.

## Use it
Code of each format: see the format guides (the same calls, one test project folder each).

### GDScript
```gdscript
var records: Array = [{"id": "sword", "power": 3}, {"id": "shield", "power": 5}]
JSONSerializer.serialize_to_file("user://items.json", records)
var back: Variant = JSONDeserializer.deserialize_from_file("user://items.json")
var result := JSONDeserializer.try_deserialize("[1, 2")
if not result.is_ok():
	print(result.get_error_message(), " at line ", result.get_error_line())
```
### C#
```csharp
var records = new Godot.Collections.Array
{
    new Godot.Collections.Dictionary { { "id", "sword" }, { "power", 3 } },
};
JsonSerializer.SerializeToFile("user://items.json", records);
var back = JsonDeserializer.DeserializeFromFile("user://items.json");
var result = JsonDeserializer.TryDeserialize("[1, 2");
if (!result.IsOk()) GD.Print(result.GetErrorMessage(), " at line ", result.GetErrorLine());
```
### C++ (GDExtension)
Not compiled yet; the calls are the bound ones.
```cpp
Array records;
JSONSerializer::serialize_to_file("user://items.json", records);
Variant back = JSONDeserializer::deserialize_from_file("user://items.json");
Ref<DataResult> result = JSONDeserializer::try_deserialize("[1, 2");
if (!result->is_ok()) {
	UtilityFunctions::print(result->get_error_message(), " at line ", result->get_error_line());
}
```

## Platforms
- Windows, Linux, macOS, Android, iOS: no limits.
- Web: no threads, so a `request_` call runs on the main thread; files only in `user://` and the PCK. Read large files record by record with a reader.
- A build without a module (`module_xml_enabled=no`): its classes do not exist; a settings file in that format gives `ERR_UNAVAILABLE`.

## Measurements
Windows 11, AMD Ryzen 9 9900X, editor build (`target=editor`, mono, no `dev_build`), game mode, 10 MiB file, median of 5. Load time of the data file resources; the numbers per class are on the class pages ([INI](Class-INI), [CSV](Class-CSV), [XML](Class-XML), [TOML](Class-TOML), [YAML](Class-YAML)).

| Class | `load()` Expected (0.3.2 baseline) | Measured |
|---|---|---|
| TOML | 289 ms | 271 ms |
| YAML | 410 ms | 346 ms |
| INI | 1162 ms | 731 ms |
| CSV | 580 ms | 369 ms |
| XML | 822 ms | 833 ms |

No exported template was measured.
