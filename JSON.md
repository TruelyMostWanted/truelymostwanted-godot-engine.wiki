# JSON

*Related: [Data Mapper](Data-Mapper), [Data Layout](Data-Layout), [CSV](CSV), [INI](INI), [Platforms](#platforms).*

The JSON module reads and writes a list of records as JSON text, without a type marker. A whole number stays an `int`; the type comes from the call. `JSON` (Godot's parser) stays as it is.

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

- `JSONReader`: `open(path, options)`, `is_eof()`, `read_record()`, `read_records()`, `close()`, `is_open()`, `get_line()`, `get_result()`. Streams record by record.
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

Web: the reader streams from `user://` or the PCK, so a large array never sits in memory twice; `request_` calls run on the main thread; writing to `res://` in an exported game fails.

## Measurements

Not measured yet: the baseline comes first.
