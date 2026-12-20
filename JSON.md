# JSON

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#73](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/73) [!154](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/154)

*Related: [Data Mapper](Data-Mapper), [Data Layout](Data-Layout), [CSV](CSV), [INI](INI), [Platforms](#platforms).*

The JSON module reads and writes a list of records as JSON text, without a type marker. A whole number stays an `int`; the type comes from the call. `JSON` is Godot's own class: `JSON.parse()`, `JSON.stringify()`.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Format](#format)<br>
3\. [Classes](#classes)<br>
4\. [Options](#options)<br>
5\. [Layout files](#layout-files)<br>
6\. [Platforms](#platforms)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## Quick start

```gdscript
var reader := JSONReader.open("user://statistics.json")
while not reader.is_eof():
	var record: Dictionary = reader.read_record()
	print(record.id, ": ", record.value)
reader.close()

var result := JSONDeserializer.try_deserialize("[1, // comment\n2]")
print(result.get_error() == ERR_PARSE_ERROR, " at line ", result.get_error_line())
```

```csharp
var reader = JsonReader.Open("user://statistics.json");
while (!reader.IsEof())
{
    var record = reader.ReadRecord().AsGodotDictionary();
    GD.Print(record["id"], ": ", record["value"]);
}
reader.Close();

var result = JsonDeserializer.TryDeserialize("[1, // comment\n2]");
GD.Print(result.GetError() == Error.ParseError, " at line ", result.GetErrorLine());
```

```cpp
Ref<JSONReader> reader = JSONReader::open("user://statistics.json");
while (!reader->is_eof()) {
	Dictionary record = reader->read_record();
	print_line(record["id"], ": ", record["value"]);
}
reader->close();

Ref<DataResult> result = JSONDeserializer::try_deserialize("[1, // comment\n2]");
print_line(result->get_error() == ERR_PARSE_ERROR, " at line ", result->get_error_line());
```

The same code is in the test project (`minimal-test-projects/json`, `Example.gd` and `Example.cs`).

## Format

```json
[
	{ "id": "kills", "value": 3 },
	{ "id": "deaths", "value": 1 }
]
```

| Rule | Value |
|---|---|
| Numbers | without `.` or exponent: `int`; otherwise `float` |
| Comments | refused (`ERR_PARSE_ERROR` with the line) |
| Top of the file | `[ ... ]` without a name; `{ "Items": [ ... ] }` with `options.name` |
| With a name | the reader takes exactly that entry or fails with `ERR_DOES_NOT_EXIST`; the writer replaces it and copies the other entries |
| Key order | order of the variables in the class |

No type marker is written. A 0.3.2 file with `$type` reads as plain keys.

## Classes

- `JSONReader`: `open(path, options)`, `is_eof()`, `read_record()`, `read_records()`, `close()`, `is_open()`, `get_line()`, `get_result()`. Reads record by record.
- `JSONWriter`, `JSONSerializer`, `JSONDeserializer`: calls with `try_` and `request_` forms as in the other formats.
- `JSONFormatter`: `pretty_print()`, `minify()`.
- `JSONEdit`: JSON part of the data edit (`check()`, `check_delay`, `max_check_size`, `options`).

## Options

`JSONOptions`: `name`, `indent`, `layout`, `build_on_worker`, `mapping`.

- `indent`: tabs or spaces only; empty writes one line; anything else is an error.
- `mapping` is never null: setting `null` gives fresh default options.
- `JSONOptions.new()` has the engine defaults; a call without options uses the Project Settings; `create_from_project_settings()` fills an object with them (`data_files/json/indent`, `data_files/mapping/*`).

## Layout files

`<name>_data_layout.json` next to the data types plain values when a call names no type. The column key is `type` in the file and `value_type` in `DataLayoutColumn`; the module maps both ways.

## Platforms

Web: the reader reads from `user://` or the PCK; `request_` calls run on the main thread; writing to `res://` in an exported game fails.

## Measurements

Windows 11, AMD Ryzen 9 9900X, editor build (`target=editor`, mono, no `dev_build`), a file of 100,000 flat records with 9 fields (about 16 MB), pages of 100 rows, median of 3 runs. Expected: the old byte scanner of 0.3.2.

| Step, JSON file into a table | Expected (0.3.2) | Measured |
|---|---|---|
| First page | 0.2 ms | 0.7 ms |
| Jump to the middle page | 11.9 ms | 22.7 to 27.4 ms |
| Read all 100,000 rows, page by page | 78.5 ms | 393 to 415 ms |

These three rows are from the first build of 0.3.3 and were not measured again.

Loading the same kind of file into a `DataTable` in one step takes 47 ms in the current build, 122 ms in 0.3.2 (GDScript, local release editor build with .NET, median of 5 rounds).

`JSONReader` itself and `JSON.parse_string()` are compared with Godot 4.8 and 0.3.2 in [What's New in 0.3.3](Whats-New-0.3.3#reading-data-files). The serializers and deserializers are not measured.
