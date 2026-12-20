# CSV

> [!IMPORTANT]
> **VERSION:** [0.2.1](Whats-New-0.2.1)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#278](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/278) [#279](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/279) [#346](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/346) and 2 more [!417](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/417) [!418](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/418)

*Related: [Data Mapper](Data-Mapper), [Data Layout](Data-Layout), [JSON](JSON), [INI](INI), [Platforms](#platforms).*

The CSV module reads and writes a table: one line is one record. Everything in the file is text; the type comes from the call, never from the file.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Format](#format)<br>
3\. [Options](#options)<br>
4\. [Layout files](#layout-files)<br>
5\. [Platforms](#platforms)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

## Quick start

```gdscript
# Write a list of records, read it back
var records: Array = [{"id": "sword", "power": 3}, {"id": "shield", "power": 5}]
var text := CSVSerializer.serialize(records)
var back: Variant = CSVDeserializer.deserialize(text)
# Options: separator
var options := CSVOptions.new()
options.separator = ";"
print(CSVSerializer.serialize(records, options))
# A result without printing an error
var result := CSVDeserializer.try_deserialize("id,power\n\"open\n")
if not result.is_ok():
	print(result.get_error_message(), " at line ", result.get_error_line())
```

```csharp
var records = new Godot.Collections.Array
{
    new Godot.Collections.Dictionary { ["id"] = "sword", ["power"] = 3 },
    new Godot.Collections.Dictionary { ["id"] = "shield", ["power"] = 5 },
};
var text = CsvSerializer.Serialize(records);
var back = CsvDeserializer.Deserialize(text);
var options = new CsvOptions { Separator = ";" };
GD.Print(CsvSerializer.Serialize(records, options));
var result = CsvDeserializer.TryDeserialize("id,power\n\"open\n");
if (!result.IsOk())
{
    GD.Print(result.GetErrorMessage(), " at line ", result.GetErrorLine());
}
```

```cpp
Variant records = Array(); // an Array of Dictionary
String text = CSVSerializer::serialize(records);
Variant back = CSVDeserializer::deserialize(text);
Ref<CSVOptions> options;
options.instantiate();
options->set_separator(";");
String semicolon_text = CSVSerializer::serialize(records, options);
Ref<DataResult> result = CSVDeserializer::try_deserialize("id,power\n\"open\n");
if (!result->is_ok()) {
	print_line(result->get_error_message(), " at line ", result->get_error_line());
}
```

The same code is in the test project (`minimal-test-projects/csv-module`, `Example.gd` and `Example.cs`).

## Format

| Rule | Value |
|---|---|
| First line | column names (`header`, on) |
| Separator | written `,`; read: `,` `;` tab detected from the first line, or `separator` |
| Quoting | RFC 4180; a cell is quoted as a whole when it holds the separator, `"`, a line break or an outer space |
| Encoding | UTF-8, a byte order mark is skipped, never written |
| Nested object | columns `reward.gold` |
| List of simple values | one cell, joined by commas: `melee,metal` |
| List of objects | its own file `items.effects.csv` with a `parent` column |
| Generated names | `key`, `index`, `parent`, `value`: a class variable of that name stops the call with an error naming it |

No type marker is written. A 0.3.2 file reads as plain columns.

## Options

`CSVOptions` (Project Settings: `data_files/csv/separator`, `header`, `line_ending`):

| Field | Default | Meaning |
|---|---|---|
| `key` | `""` | name of the key column |
| `separator` | `""` | empty: written `,`, detected on read; else one character |
| `header` | `true` | first line holds the column names |
| `line_ending` | `0` (`LINE_ENDING_LF`) | `1` is `LINE_ENDING_CRLF` |
| `layout` | `null` | names and types of the columns |
| `build_on_worker` | `false` | `request_` calls build objects on the worker |
| `mapping` | `null` | never null: setting `null` gives fresh default options |

## Layout files

`items_data_layout.csv` next to `items.csv` holds `name,type,kind,enum_names,object_class` of every column. A file call without a type reads it to type the cells.

## Platforms

Web: reads line by line from `user://` or the PCK; `request_` calls run on the main thread; writing to `res://` in an exported game is `ERR_FILE_CANT_WRITE`. No other limits.

## Measurements

Windows 11, AMD Ryzen 9 9900X, editor build (`target=editor`, mono, no `dev_build`), game mode, a 10 MiB file, median of 5. No exported template was measured.

| Value of the `CSV` resource | Expected | Measured |
|---|---|---|
| `load()` time | 580 ms (0.3.2 baseline) | 369 ms |
| Memory after `load()` | 102 MB plus the dictionaries (baseline 92 MB plus the 10.5 MB of kept UTF-8 text) | 200 MB |

The serializers and deserializers of this module are not measured.
