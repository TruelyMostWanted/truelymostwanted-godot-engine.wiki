# CSV

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#73](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/73)

**Inherits:** [TextFile](Class-TextFile) < [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A CSV file as a resource, with its text and its rows.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Property Descriptions](#property-descriptions)<br>
&emsp;3.1\. [data](#data)<br>
&emsp;3.2\. [text](#text)<br>
4\. [What differs from the other formats](#what-differs-from-the-other-formats)<br>
5\. [A file that does not load](#a-file-that-does-not-load)<br>
6\. [Notes](#notes)<br>
7\. [Measurements](#measurements)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)
<!-- /toc -->

## Description

A `.csv` or `.tsv` file loads as a [CSV](Class-CSV) resource. `data` is an `Array` with one `Dictionary` per line, from the column name to the cell. CSV has no types, so every cell is a `String`; typed values come from [CSVDeserializer](Class-CSVDeserializer).

The file is read when it loads. `load("a.yaml") as CSV` is `null` for a file of another format. A field `@export var x: CSV` accepts only CSV files. The text is the truth and `data` is a view of it: they always match. Typed objects come from [CSVDeserializer](Class-CSVDeserializer); writing comes from [CSVSerializer](Class-CSVSerializer); large files from [CSVReader](Class-CSVReader). The members `get_text()`, `set_text()`, `load()`, `save()`, `get_error_message()`, `get_error_line()` and `get_error_column()` are those of [TextFile](Class-TextFile).

**C++ (GDExtension)**
```cpp
Ref<CSV> file = ResourceLoader::get_singleton()->load("res://data/file.csv");
if (file.is_valid()) {
	Variant data = file->get_data(); // read-only
	UtilityFunctions::print(file->get_text());
} else {
	// Not a valid CSV file: load() gave null and printed the error with its line.
}
```

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `Variant` | [data](#data) | read-only |
| 0.3.3 | `String` | [text](#text) | `""` |

## Property Descriptions

### data
The lines of the file as an `Array` with one `Dictionary` per line (column name to `String`). The first line is the header. Every line has every column; an empty or missing cell is an empty `String`. Empty lines are left out. It is read-only at every level and not stored. After a parse error, and without a text, it is `[]`. For a copy that can be changed use `duplicate(true)`.

### text
The text of the file with its comments, through `get_text()` and `set_text()`. Setting it parses the text, fills `data` and emits `changed`. It is stored, so `duplicate()` keeps it, and it is hidden in the Inspector. When the text is not valid, `get_error_message()`, `get_error_line()` (1-based, `0` = none or unknown) and `get_error_column()` tell why.

## What differs from the other formats

- **Rows:** `data[row][column_name]`, for example `data[0]["price"]`.
- **Separator:** a tab for `.tsv`. In other files it is the one of comma, semicolon and tab that appears most often in the first line. The Project Settings `data_files/csv/*` do not change how the resource reads a file; they apply to [CSVOptions](Class-CSVOptions) calls.
- **Memory:** every line becomes a `Dictionary`.

## A file that does not load

- a column without a name, or two columns with the same name (names that differ only in case or underscores are the same): the error is on line 1 and names the column,
- a line with more cells than columns.

For a file without a header line use [CSVReader](Class-CSVReader) or [CSVDeserializer](Class-CSVDeserializer) with `CSVOptions.header` turned off and a `CSVOptions.layout`. These files loaded in 0.3.2, so the release notes name it.

In a game, `load()` prints the error with its line and gives `null`, as for `JSON`. The editor gives the resource with its error, so you can repair the file. `load(path)` on an existing resource returns the error and sets the message; `text` and `data` stay as they were.

## Notes

- **Translation CSV:** a translation file is not a `CSV` resource; its import is unchanged ([ResourceImporterCSVTranslation](https://docs.godotengine.org/en/stable/classes/class_resourceimportercsvtranslation.html)).
- **Excel:** a BOM is kept on save.
- **Change a value:** make a deep copy of `data`, change it, write it with [CSVSerializer](Class-CSVSerializer). The new text has no comments. To keep comments, change `text` and call `save()`.
- **Saving** writes `text` unchanged. A UTF-8 byte order mark (BOM) of the file is kept; `text` does not show it, and `duplicate()` has none. A file that could not be read (for example not valid UTF-8) is never overwritten: `save()` to its path returns `ERR_FILE_CANT_WRITE` until it was read.
- **Read again in a game:** `x.load(x.resource_path)`. The editor does this after an outside edit.
- **Threads:** the text is parsed on load, so `ResourceLoader.load_threaded_request()` parses on a worker thread.
- **Export:** like `JSON`, by "Export all resources" or as a dependency of a scene. This also packs private files of this type: name them in the exclude filter of the export preset.
- **Web:** `data` makes one read-only `Dictionary` or `Array` per node of the file, and a frame stops while the file is parsed (no threads). Read large files with [CSVReader](Class-CSVReader).
- **Module off:** the class does not exist and `load()` fails. `FileAccess` still reads the text.

See also [TextFile](Class-TextFile), [Migrate From 0.3.2 To 0.3.3](Migrate-From-0.3.2-To-0.3.3).

## Measurements

Windows 11, AMD Ryzen 9 9900X, editor build (`target=editor`, mono, no `dev_build`), game mode, a 10 MiB file, median of 5. No exported template was measured.

| Value of the `CSV` resource | Expected | Measured |
|---|---|---|
| `load()` time | 580 ms (0.3.2 baseline) | 369 ms |
| Memory after `load()` | 102 MB plus the dictionaries (baseline 92 MB plus the 10.5 MB of kept UTF-8 text) | 200 MB |

## Example

**GDScript**
```gdscript
@export var items: CSV # Accepts only CSV files.

func _ready():
	for row in items.data:
		print(row["name"], " costs ", row["price"].to_int())

	var rows = items.data.duplicate(true)
	rows[0]["price"] = 25
	CSVSerializer.serialize_to_file("user://items.csv", rows)
```

**C#**
```csharp
[Export]
public Csv Items { get; set; } // Accepts only CSV files.

public override void _Ready()
{
	foreach (var row in Items.Data.AsGodotArray())
	{
		GD.Print(row.AsGodotDictionary()["name"], " costs ", row.AsGodotDictionary()["price"].AsString().ToInt());
	}

	var rows = Items.Data.AsGodotArray().Duplicate(true);
	rows[0].AsGodotDictionary()["price"] = 25;
	CsvSerializer.SerializeToFile("user://items.csv", rows);
}
```

## Guides

- [Data File Inspector](Data-File-Inspector)
- [Files, formats and loading](Files-Formats-And-Loading)
- [Migrate From 0.3.2 To 0.3.3](Migrate-From-0.3.2-To-0.3.3)
- [Text Serialization](Text-Serialization)
