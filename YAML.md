# YAML

> [!IMPORTANT]
> **VERSION:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#36](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/36) [#155](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/155) [!64](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/64) [!162](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/162) [!302](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/302) and 1 more

*Related: [Data Mapper](Data-Mapper), [Data Layout](Data-Layout), [JSON](JSON), [CSV](CSV), [INI](INI), [Platforms](#platforms).*

The YAML module reads and writes a list of records as YAML text, without a type marker. A whole number stays an `int`; the type comes from the call. A `.yaml` file also loads as a [YAML](Class-YAML) resource with its text and its first document as `data` ([Text Files](Text-Files)); the reader, the writer, the serializer and the deserializer below read and write records.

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
var reader := YAMLReader.open("user://statistics.yaml")
while not reader.is_eof():
	var record: Dictionary = reader.read_record()
	print(record.id, ": ", record.value)
reader.close()

var result := YAMLDeserializer.try_deserialize("a:\n  b: 1\n c: 2\n")
print(result.get_error() == ERR_PARSE_ERROR, " at line ", result.get_error_line())
```

```csharp
var reader = YamlReader.Open("user://statistics.yaml");
while (!reader.IsEof())
{
    var record = reader.ReadRecord().AsGodotDictionary();
    GD.Print(record["id"], ": ", record["value"]);
}
reader.Close();

var result = YamlDeserializer.TryDeserialize("a:\n  b: 1\n c: 2\n");
GD.Print(result.GetError() == Error.ParseError, " at line ", result.GetErrorLine());
```

```cpp
Ref<YAMLReader> reader = YAMLReader::open("user://statistics.yaml");
while (!reader->is_eof()) {
	Dictionary record = reader->read_record();
	print_line(record["id"], ": ", record["value"]);
}
reader->close();

Ref<DataResult> result = YAMLDeserializer::try_deserialize("a:\n  b: 1\n c: 2\n");
print_line(result->get_error() == ERR_PARSE_ERROR, " at line ", result->get_error_line());
```

The same code is in the test project (`minimal-test-projects/yaml/scripts/gd/Example.gd` and `minimal-test-projects/yaml/scripts/cs/Example.cs`).

## Format

```yaml
- id: kills
  value: 3
- id: "no"
  tags:
    - melee
    - metal
```

| Rule | Value |
|---|---|
| Style written | block style; `[]` for an empty list, `{}` for an empty record; never a tag, anchor, `---` or inline style |
| Booleans | only `true` and `false`; `yes`, `on`, `True` are text |
| Null | `null`, `~` and an empty value |
| Numbers | `3`, `0x1F`: `int`; `3.0`, `1e3`, `.inf`: `float`; `1_000`, `+3`, a date, `12:30` are text |
| Text that looks like another value | quoted when written (`"3"`, `"yes"`, `"2001-12-14"`), so it reads back as text |
| Reading | comments, block texts (`|`, `>`), inline style `{}` / `[]`, anchors, aliases and merge keys (`<<`); an alias is a copy |
| Tags | ignored, one warning per tag |
| More documents | only the first is read, with a warning; `read_documents()` gives all of them |
| Top of the file | a list, or one top mapping (one record); with `options.name` the entry of that name |
| With a name | the reader takes exactly that entry or fails with `ERR_DOES_NOT_EXIST`; the writer replaces it in place and copies the other entries line by line with their `#` comments |
| Errors | `ERR_PARSE_ERROR` with line and column |

The writer refuses a named write with `ERR_INVALID_DATA` and leaves the old file untouched when the old file is no valid YAML, has more than one document, has a top mapping in inline style, has a top that is no mapping, or holds an anchor inside the replaced entry.

Limits: 16 MiB for a single value (a list is not limited as a whole); anchored values and alias copies 16 MiB each per document (`ERR_OUT_OF_MEMORY`); an integer outside 64 bits reads as `float` with a warning; a key twice in one mapping warns and the last wins.

No type marker is written. A file of an earlier version with `$type` reads as plain keys.

## Classes

- `YAMLReader`: `open(path, options)`, `is_eof()`, `read_record()`, `read_records()`, `read_documents()`, `close()`, `is_open()`, `get_line()`, `get_result()`. The reader parses the whole file when it opens; there is no streaming.
- `YAMLWriter`, `YAMLSerializer`, `YAMLDeserializer`: calls with `try_` and `request_` forms as in the other formats. `YAMLWriter` writes through a 64 KiB buffer to `<path>.tmp` and renames on `close()`.

## Options

`YAMLOptions`: `name`, `indent_width`, `quotes`, `layout`, `build_on_worker`, `mapping`.

- `indent_width`: 2 to 8 spaces, default 2; any other value is refused with an error message.
- `quotes`: `QUOTE_STYLE_DOUBLE` (default) or `QUOTE_STYLE_SINGLE`. A text with a line break or an escape stays double-quoted.
- `mapping` is never null: setting `null` gives fresh default options.
- `YAMLOptions.new()` has the engine defaults; a call without options uses the Project Settings; `create_from_project_settings()` fills an object with them (`data_files/yaml/indent_width`, `data_files/yaml/quotes`, `data_files/mapping/*`).

## Layout files

`<name>_data_layout.yaml` next to the data types plain values when a call names no type. The column key is `type` in the file and `value_type` in `DataLayoutColumn`; the module maps both ways.

## Platforms

Web: `request_` calls run on the main thread; writing to `res://` in an exported game fails. The reader holds the whole file in memory while it parses, so a very large file costs memory on the web; use a list of records and keep a file below a few MiB there.

## Measurements

Windows 11, AMD Ryzen 9 9900X, editor build (`target=editor`, mono, no `dev_build`), game mode, a 10 MiB file, median of 5. No exported template was measured.

| Value of the `YAML` resource | Expected | Measured |
|---|---|---|
| `load()` time | 410 ms (0.3.2 baseline) | 346 ms |
| Memory after `load()` | 175 MB (baseline 164 MB plus the 10.5 MB of kept UTF-8 text) | 179 MB |

The serializers and deserializers of this module are not measured.
