# Migrate From 0.3.2 To 0.3.3

You updated a project from 0.3.2 and a script no longer finds a class or a function. This page lists what was removed or renamed, what you had, and what to write now. Work from the top: the first section is the one most projects need.

<!-- toc -->
**Contents**

1\. [The data files are resources now](#the-data-files-are-resources-now)<br>
&emsp;1.1\. [Change a value](#change-a-value)<br>
&emsp;1.2\. [Read a value, a row, a document](#read-a-value-a-row-a-document)<br>
&emsp;1.3\. [Rules that are new](#rules-that-are-new)<br>
2\. [JSON is Godot's class again](#json-is-godots-class-again)<br>
3\. [Resources to text: the serializers of the modules](#resources-to-text-the-serializers-of-the-modules)<br>
4\. [Readers and writers](#readers-and-writers)<br>
5\. [Project Settings](#project-settings)<br>
6\. [Data tables](#data-tables)<br>
7\. [Editor and docks](#editor-and-docks)<br>
8\. [Other changes](#other-changes)
<!-- /toc -->

## The data files are resources now

In 0.3.2 `TOML`, `INI`, `CSV`, `XML` and `YAML` had editing functions. In 0.3.3 each one is a resource that holds the **text** of the file and a **read-only `data`** view of it. To change a value, you change a copy of `data` and write it with the serializer of the format. See [CSV](Class-CSV), [INI](Class-INI), [XML](Class-XML), [YAML](Class-YAML), [TOML](Class-TOML).

| You had (0.3.2) | Write now |
|---|---|
| `parse(text)`, `parse_string(text)` | `set_text(text)` on a new `TOML`, `INI`, ...; then `data` and `get_error_message()` |
| Setting `data`, `stringify()`, `encode_to_text()` and every editing function | Change a copy of `data`, then the `<Format>Serializer`. XML: change `text` |
| `get_parsed_text()`, `clear()`, `get_recognized_extensions()` | `get_text()`, `set_text("")`, nothing |
| `TOML.get_value("a.b", "key")`, `get_tables()` | `data["a"]["b"]["key"]`, `data.keys()` |
| `INI.get_value()`, `get_sections()` | `data`; values are now text. Godot values and encryption: `ConfigFile` |
| `YAML.get_document_count()` | `YAMLReader.open(path).read_documents().size()` |
| `CSV.get_row()`, `get_cell()`; rows of cells | `data[row]`, `data[row][column_name]` |
| `CSV.header`, `delimiter`, `headers = false` | `CSVReader.get_column_names()`, `CSVOptions.separator`, `CSVOptions.header` with a layout |
| `XML.get_root()`, `find_first()`, class `XMLElement` | Walk `data` (`name`, `attributes`, `children`, `text`) |
| Class `CFG` | `ConfigFile` |
| Class `TextDataFile` | `TextFile` for plain text; the five classes above for data files |

### Change a value

Before, you set the value on the resource. Now you copy `data`, change the copy and write it. The new text has no comments; to keep them, change `text`.

**GDScript**
```gdscript
# 0.3.2: config.set_value("server", "port", 9000); config.save(path)
var values: Dictionary = config.data.duplicate(true)
values["server"]["port"] = 9000
TOMLSerializer.serialize_to_file("user://server.toml", values)
```

**C#**
```csharp
// 0.3.2: config.SetValue("server", "port", 9000); config.Save(path);
var values = config.Data.AsGodotDictionary().Duplicate(true);
values["server"].AsGodotDictionary()["port"] = 9000;
TomlSerializer.SerializeToFile("user://server.toml", values);
```

### Read a value, a row, a document

**GDScript**
```gdscript
var port: int = config.data["server"]["port"]          # TOML
var price: int = items.data[0]["price"].to_int()       # CSV, every cell is a String
var width: int = ini.data["video"]["width"].to_int()   # INI, every value is a String
var docs := YAMLReader.open("res://units.yaml").read_documents()  # all YAML documents
var names := CSVReader.open("res://items.csv").get_column_names()
```

**C#**
```csharp
int port = config.Data.AsGodotDictionary()["server"].AsGodotDictionary()["port"].AsInt32();
int price = items.Data.AsGodotArray()[0].AsGodotDictionary()["price"].AsString().ToInt();
int width = ini.Data.AsGodotDictionary()["video"].AsGodotDictionary()["width"].AsString().ToInt();
var docs = YamlReader.Open("res://units.yaml").ReadDocuments();
var names = CsvReader.Open("res://items.csv").GetColumnNames();
```

### Rules that are new

- **Wrong type:** a field `@export var config: TOML` accepts only TOML files. `load("a.yaml") as TOML` is `null` without a message.
- **Invalid file:** in a game `load()` prints the error with its line and gives `null`. The editor gives the resource with its error.
- **CSV without a usable header** (a column without a name, or two with the same name) does not load any more. The error names line 1 and the column. For such a file use `CSVReader` or `CSVDeserializer` with `CSVOptions.header = false` and a layout.
- **INI:** `/` in a section and `.` in a key nest (`window.width=800` in `[video]` is `data["video"]["window"]["width"]`). A section `[Audiobus.Music]` is one record with that label; write `[Audiobus/Music]` to put it below `Audiobus`. `size=1` beside `size.x=2`, `[items/1]` without `[items/0]`, an empty name and values over several lines do not load.
- **XML is read only:** `XMLSerializer` cannot write the element tree back. To change a foreign XML file, change `text` and call `save()`.
- **Export:** "Export all resources" now packs every `.ini`, `.csv`, `.tsv`, `.xml`, `.yaml`, `.yml` and `.toml` file, like `.json`. Put private files into the exclude filter of the export preset. `override.cfg` and `export_presets.cfg` are never packed as data files.
- **`.cfg`:** it loads as a `TextFile`; `ConfigFile` reads its values.
- **Saving:** a UTF-8 byte order mark is kept on save (0.3.2 dropped it); a `duplicate()` has none. A file that `load()` could not read (for example a `.csv` from a spreadsheet in an old Windows encoding, which is not UTF-8) is never overwritten: `save()` to its path returns `ERR_FILE_CANT_WRITE` until it was read, and the editor shows a message. Convert the file to UTF-8 and load it again. The same holds for a `.md` file that is not valid UTF-8: in a game `load()` gives `null` with an error, the editor gives the resource with its error and no text. `TextFile.load()` sets `get_error_message()` for a file it cannot read.

## JSON is Godot's class again

`JSON` is the class of Godot 4.8, a `Resource` and no `TextFile`. See [JSON](Class-JSON).

| You had (0.3.2) | Write now |
|---|---|
| `indent`, `spacing`, `root_key`, `Whitespace` | `JSON.stringify(data, indent)` or `JSONOptions.indent` |
| `load()`, `save()`, `get_text()`, `set_text()`, `has_text()`, `clear()`, `get_error_column()` | `JSON.parse(text, true)` with `get_parsed_text()`, `ResourceSaver.save()`, or `JSONSerializer` |
| `encode_to_text()` | `JSON.stringify(data, indent)` or `JSONSerializer` |

**GDScript**
```gdscript
# 0.3.2: json.set_text(text); json.save("user://a.json")
var json := JSON.new()
if json.parse(text, true) == OK:   # check the returned Error
	ResourceSaver.save(json, "user://a.json")
```

**C#**
```csharp
var json = new Json();
if (json.Parse(text, true) == Error.Ok)
{
    ResourceSaver.Save(json, "user://a.json");
}
```

- A `.json` saved from data uses tabs (was two spaces). A `JSON` without data saves `null` (was `{}`).
- `get_error_message()` keeps the old message after a later good `parse()`; `changed` is not emitted by `parse()`.
- A `JSON` in a `.tscn` or `.tres` gives no warning any more. In C#, the argument of `Json.Parse()` is `jsonText` again.

## Resources to text: the serializers of the modules

| You had (0.3.2) | Write now |
|---|---|
| `ResourceTextSerializer` (`serialize`, `deserialize`, `resource_to_dictionary`, `dictionary_to_resource`, `can_serialize`, `is_format_available`, `get_available_formats`, `get_format_extension`, `get_format_from_extension`, `Format`, `TEXT_LAYOUT_VERSION`) | `DataMapper` and the serializer of the module, for example `JSONSerializer.serialize(object)` |
| `JSON.serialize()`, `INI.serialize()`, `CSV.serialize()`, `XML.serialize()`, `TOML.serialize()` and `deserialize()` | `<Format>Serializer` and `<Format>Deserializer` |
| Saving a resource with `ResourceSaver.save()` into `.json`, `.ini`, `.csv`, `.xml`, `.toml`, and loading it back | `.tres`, or the module serializers |
| `ResourceTextSerializer.FORMAT_CSV`, `FORMAT_INI` | `LocalizationCatalog.TEXT_FORMAT_CSV`, `SpriteSheet.TEXT_FORMAT_INI` |
| `SerializerOptions`, `PropertyFilter` | `<Format>Options` (for example `CSVOptions`), `DataMapperOptions` with its selection |
| Text round trip of `FlowGraph` and `AudioCommands` through JSON, YAML, TOML, CSV, INI, XML | Mermaid text (`FlowGraph`) and `.tres` |
| `TOML.get_marker_type()`, `write_resource()`, `parse_resource()` (C++ only) | the module serializers |

**GDScript**
```gdscript
# 0.3.2: ResourceTextSerializer.serialize(stats, ResourceTextSerializer.FORMAT_JSON)
var text := JSONSerializer.serialize(stats)
JSONSerializer.serialize_to_file("user://statistics.json", stats)
var back := JSONDeserializer.deserialize_from_file("user://statistics.json", "Statistic")
```

**C#**
```csharp
string text = JsonSerializer.Serialize(stats);
JsonSerializer.SerializeToFile("user://statistics.json", stats);
var back = JsonDeserializer.DeserializeFromFile("user://statistics.json", "Statistic");
```

The type is a class name (a text) for an engine class, or a script for your own class (`MyItem`, a `class_name`). An engine class passed as an identifier (`Statistic`) is refused with an error.

## Readers and writers

The abstract `RecordReader` and `RecordWriter` and the classes `CSVRecordReader`, `INIRecordReader`, `JSONRecordReader`, `XMLRecordReader`, `TOMLRecordReader`, `YAMLRecordReader` (and the same with `Writer`) are gone. Use `CSVReader` / `CSVWriter`, `INIReader` / `INIWriter`, `JSONReader` / `JSONWriter`, `XMLReader` / `XMLWriter`, `TOMLReader` / `TOMLWriter`, `YAMLReader` / `YAMLWriter`. Rows of a file with a jump to a row (`.csv`, `.json`, `.gdtable`, SQLite) come from `DataTableReader`.

**GDScript**
```gdscript
var reader := CSVReader.open("user://items.csv")   # was CSVRecordReader
while not reader.is_eof():
	var row: Dictionary = reader.read_record()
reader.close()
```

**C#**
```csharp
var reader = CsvReader.Open("user://items.csv");
while (!reader.IsEof())
{
    var row = reader.ReadRecord();
}
reader.Close();
```

Lost with them:

- Streaming a hand-built XML document (`begin_element()`, `add_attribute()`, `write_cdata()`, ...) and `parse_document()`. Build the text yourself, or keep your own class and write it with `XMLSerializer`.
- `count_records()`.
- `SerializerOptions.max_record_size`: a record is at most 16 MiB now.
- JSON paging moved to `JSONReader`. A `.json` file read row by row: a top object with one list entry gives that list, a dictionary of records gives rows with the keys as a `Key` column, any other object is one row. Such a top object is read whole and fails over 16 MiB (a top list streams without limit). A row that is not an object is an error. Numbers keep their JSON type. Jump and full read are slower than the old byte scanner.
- INI with a layout: `INIOptions.layout` types the records of one list; set `INIOptions.name` to read the sections below one name typed.

## Project Settings

The settings `filesystem/resources/text_formats/enums_as_names`, `sort_keys`, `full_precision_floats`, `csv_headers`, `ini_value_style`, `xml_declaration` and `ini_plain_values` are removed. Only `indent` and `csv_delimiter` of that group stay. A `project.godot` that still has the others keeps the keys; the engine ignores them. Files and text written by the engine use the defaults: enums as names, keys in property order, shortest float form, CSV with a header row, plain values in settings INI, XML with a declaration. Files written with other values read the same; the next save writes the defaults.

`filesystem/data_tables/schema_files` is removed: the schema classes are gone (`DataTable.validate()` checks the key column; types come from a `DataLayout`). New: `data_files/docks/max_file_size_mb` (default 4), the size limit of the data docks.

The options of the formats are now in `data_files/*` (for example `data_files/csv/separator`, `data_files/json/indent`, `data_files/mapping/name_case`) and in the options classes, for example `CSVOptions.separator` instead of the delimiter of a loaded `CSV`.

**GDScript**
```gdscript
# 0.3.2: csv.delimiter = ";"
var options := CSVOptions.new()
options.separator = ";"
CSVSerializer.serialize_to_file("user://items.csv", rows, options)
```

**C#**
```csharp
var options = new CsvOptions { Separator = ";" };
CsvSerializer.SerializeToFile("user://items.csv", rows, options);
```

## Data tables

| You had (0.3.2) | Write now |
|---|---|
| `DataTable.create_from_array(items, null, options)` with `SerializerOptions` | `DataTable.create_from_array(items, layout, DataMapperOptions)` with the selection of properties |
| `DataTable.save_array()`, `load_array()`, `load_table()`, `save()` | `CSVSerializer` / `CSVDeserializer` (`serialize_to_file`, `deserialize_from_file_into`) per format; `ResourceSaver.save(table, path)` |
| `DataTable.to_text()`, `create_from_text()`, `get_format_issue()` | the serializers; `validate()` returns a `DataResult` |
| `DataTableSchema`, `DataTableColumn`, `DataTableValidation`, `DataTableValidationOptions` | `DataLayout` with `DataLayoutColumn`, `DataTable.key_column` and `validate()`; `validate(true)` returns a `DataResult` with `get_warnings()` |
| `CSV.new().load(path)` for rows | `CSVDeserializer.deserialize_from_file(path)` |
| `DataTableRows.SaveAll/LoadAll/LoadArray/Open(path)` (C#) | `CSVDeserializer.DeserializeFromFileInto`, `JSONSerializer.SerializeToFile`, `DataTableRows.ToTable` and `DataTableRows.Open<T>(table)` |

**Column names in C#:** `DataTable.CreateFromArray()` names the columns in snake_case: `ItemName` becomes `item_name`. To keep the 0.3.2 names, set `DataMapperOptions.NameCase` to `AsDeclared`. Reading is tolerant: `FillArray()`, `ReadObject()`, `ReadEachInto()`, `DataTableArrayIndex` and `DataTableRows<T>` match columns in any name case, so old files with `ItemName` still read.

**GDScript**
```gdscript
var options := DataMapperOptions.new()
options.name_case = DataMapperOptions.NAME_CASE_AS_DECLARED  # keep ItemName
var table := DataTable.create_from_array(items, null, options)
```

**C#**
```csharp
var options = new DataMapperOptions { NameCase = DataMapperOptions.NameStyle.AsDeclared };
var table = DataTable.CreateFromArray(items, null, options);
```

Translation files: `CSV.validate_translation()` is gone with the old class; the import of a translation CSV is unchanged. The delimiter of a catalog file comes from the Project Settings (`data_files/csv/separator`).

## Editor and docks

- **`DataEdit` is replaced by `JSONEdit`** for JSON. For CSV, INI, XML, YAML and TOML there is no control that checks while typing: use a `CodeEdit` and the `try_deserialize()` of the format (`get_error_line()`). Lost with `DataEdit`: `format`, `target`, `CheckState`, `splice()`, the signal `checked(state)` (`JSONEdit` has `checked(result)`), the gutter sign and the tooltip of the error line, the theme items `DataEdit/colors/*` (`JSONEdit` has `mark_color`), and the colors of the formats in a game.
- **Editor plugins:** a format of a plugin reports the line of an error with `EditorDataFormat._check_text()` and `check_text()`. `.cfg` files are checked now too.
- **Script tab:** it marks the first error only. The count of issues in the status bar and the jump from issue to issue are gone for data files (Markdown still shows its count).
- **Inspector:** the per-format views of `YAML` and `TOML` are gone. The shared preview shows every data file, also inside a scene.
- **Grid:** copy and paste use tab-separated text. The CSV highlighter takes a tab for `.tsv`, else the separator of the Project Settings.
- **Docks:** the 0.3.2 Data Tables, Data Tree and INI docks are gone. The Tables, Tree and SQLite Database docks replace them ([Data Docks](Data-Docks)). A file above the size limit is not shown; there is no streaming of data files in 0.3.3.
- **`.tsv`:** the Tables dock opens it with a tab whatever the cells hold. An edit of a CSV file keeps its separator (before: rewritten with commas).

## Other changes

- **`LocalizationCatalog.validate()`:** the line of the first problem is `DataResult.get_error_line()`, `0` means none (was `-1`). Every warning of a catalog loaded from a file starts with `Line <n>: `.
- **`Command`:** a `DataLayoutColumn` has no range, required flag or default. Defaults are `Command.default_values` (a parameter without one is required). The engine does not check a range (`/item add torch 500`): the callable of the game refuses the value.
- **Settings files in XML** and the text of the `TextValues` table need the xml module. With `module_xml_enabled=no` such a settings file gives `ERR_UNAVAILABLE` (TOML and YAML already did). The bytes written did not change.
- **XML settings edited by hand:** a value of white space only outside CDATA reads as empty text.
- **Settings INI and localization catalog INI:** no byte changed.
