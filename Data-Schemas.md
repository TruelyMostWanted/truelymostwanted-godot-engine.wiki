# Data schemas

Check a data file before the game uses it: a CSV of units, a JSON of enemies, an INI of settings, a YAML or XML of levels. A `DataTableSchema` lists the fields a file must have (type, range, enum, pattern, required, unique). The editor uses it to mark wrong values while you type and to type the cells of the [CSV Table](CSV#in-the-editor) dock; your code gets every problem with its field, row, column and line. One schema works for [CSV](CSV), [INI](INI), [JSON](JSON), [TOML](TOML), [YAML](YAML) and [XML](XML).

The examples use the files of the format guides: `units.csv` and `units_schema.tres` from the test-project folder [`csv`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/csv), `enemies.json` from [`json`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/json), and `monsters.ini` from [`data-schemas`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/data-schemas), whose `scenes/example_gd.tscn` runs the snippets below.

<!-- toc -->
**Contents**

1\. [The schema in the Inspector](#the-schema-in-the-inspector)<br>
2\. [Live errors and the Data Tables dock](#live-errors-and-the-data-tables-dock)<br>
3\. [The file](#the-file)<br>
4\. [Using the API](#using-the-api)<br>
5\. [Lines, options and the result](#lines-options-and-the-result)<br>
6\. [Other formats](#other-formats)<br>
&emsp;6.1\. [Validate an INI file](#validate-an-ini-file)<br>
&emsp;6.2\. [Validate JSON](#validate-json)<br>
&emsp;6.3\. [Validate YAML and TOML](#validate-yaml-and-toml)<br>
&emsp;6.4\. [Validate XML](#validate-xml)<br>
7\. [Check all data files in one step](#check-all-data-files-in-one-step)<br>
8\. [Schema from a resource](#schema-from-a-resource)<br>
&emsp;8.1\. [In the editor](#in-the-editor)<br>
&emsp;8.2\. [In code](#in-code)<br>
&emsp;8.3\. [What the fields look like](#what-the-fields-look-like)<br>
9\. [Further](#further)
<!-- /toc -->

## The schema in the Inspector

A schema is a resource. Create a `DataTableSchema` in the FileSystem dock (**Create New > Resource**), add one `DataTableColumn` per column or key to **Columns** and save it, here as `units_schema.tres` for the `units.csv` of the [CSV](CSV) guide. Click a field to edit it: `class` is a `String` with the hint **Enum** and the names `warrior,ranger,caster`.

![Inspector of units_schema.tres: four DataTableColumns, the class field opened with Type String, Hint Enum and Hint String warrior,ranger,caster; Extra Columns Reject; File Patterns with one path](images/Data-Schemas/insp-schema.png)

| Field property | Meaning |
|---|---|
| **Name** | The key, CSV column or XML attribute. |
| **Type** | The `Variant` type of the value; text values (CSV cells, attributes) must convert to it. |
| **Hint**, **Hint String** | As for an exported property: **Range** (`1,200,1`, optional `or_greater`, `or_less`) or **Enum** (`warrior,ranger,caster`; `Low,High:5` gives values like `@export_enum`). |
| **Required** | The key or column must exist. |
| **Unique** | No two rows may have the same value. |
| **Allow Empty** | An empty value is fine (default on). |
| **Default Value** | Used for empty or unconvertible values when the game reads typed values. |
| **Pattern** | A regular expression the whole value must match. |
| **Schema**, **Element Schema**, **Element Type** | Nested data: a `Dictionary` value, the records of an `Array`, the elements of a plain `Array`. |

**Extra Columns** decides what happens with keys that are no column: **Reject** (default, catches typos), **Allow**, or **Match Template**, which checks each of them with **Extra Column Template** (one schema for every section of an INI file). **File Patterns** says which files the schema describes.

## Live errors and the Data Tables dock

List the schema in **Project Settings > Filesystem > Data > Schema Files** (`filesystem/data_tables/schema_files`) and give it **File Patterns** that match the file (globs such as `res://csv/resources/units*.csv`). The first listed schema whose patterns match an open file is used, so the order of the list decides between overlapping patterns.

```ini
[filesystem]

data/schema_files=PackedStringArray("res://csv/resources/units_schema.tres")
```

Now the script editor checks `units.csv` on its idle timer (`text_editor/completion/idle_parse_delay`): every line with an issue is marked, the status line shows `N issues. Line L: message`, and a click on the status line jumps to the next issue. JSON, INI, TOML, YAML and XML files get the same check; without a schema, only parse errors are shown.

![units.csv in the script editor with the ghost row marked and the status line "3 issues. Line 5: class: unknown is not one of: warrior,ranger,caster."](images/Data-Schemas/text-csv-units.png)

The **CSV Table** dock uses the same schema: `bool` fields are check boxes, enum fields option lists, and rejected cells are red with the message as tooltip. A value that fits neither (`unknown`, `maybe`) stays text, so you see what is wrong.

![Data Tables dock of units.csv: the ghost row shows unknown, 500 and maybe in red text cells](images/Data-Schemas/csv-table-dock.png)

Two editor settings keep big files fast: above `text_editor/data_files/schema_validation_max_size_mb` (2) only parse errors are checked, above `text_editor/data_files/live_parse_max_size_mb` (10) nothing is checked while typing.

## The file

`units_schema.tres` is an ordinary resource file:

```ini
[gd_resource type="DataTableSchema" format=3]

[sub_resource type="DataTableColumn" id="DataTableColumn_name"]
name = &"name"
type = 4
unique = true
allow_empty = false

[sub_resource type="DataTableColumn" id="DataTableColumn_class"]
name = &"class"
type = 4
hint = 2
hint_string = "warrior,ranger,caster"

[sub_resource type="DataTableColumn" id="DataTableColumn_hp"]
name = &"hp"
type = 2
hint = 1
hint_string = "1,200,1"

[sub_resource type="DataTableColumn" id="DataTableColumn_ranged"]
name = &"ranged"
type = 1

[resource]
columns = Array[DataTableColumn]([SubResource("DataTableColumn_name"), SubResource("DataTableColumn_class"), SubResource("DataTableColumn_hp"), SubResource("DataTableColumn_ranged")])
file_patterns = PackedStringArray("res://csv/resources/units.csv")
```

## Using the API

The editor check is editor only. In a game, call `validate()` yourself: nothing is checked on load, so a game that never validates pays nothing. The text formats (`CSV`, `INI`, `XML`, `TOML`, `YAML`) have `validate(schema, options)`; for other data, `schema.validate(data)` takes a `Dictionary`, an `Array` of records or an `Array` of rows.

**GDScript**
```gdscript
var units := load("res://csv/resources/units.csv") as CSV
var schema := load("res://csv/resources/units_schema.tres") as DataTableSchema
var result := units.validate(schema)
for i in result.get_issue_count():
	print("Row %d, column %d: %s" % [result.get_issue_row(i), result.get_issue_column(i), result.get_issue_message(i)])
```

**C#**
```csharp
var units = GD.Load<Csv>("res://csv/resources/units.csv");
var schema = GD.Load<DataTableSchema>("res://csv/resources/units_schema.tres");
DataTableValidation result = units.Validate(schema);
for (int i = 0; i < result.GetIssueCount(); i++)
    GD.Print($"Row {result.GetIssueRow(i)}, column {result.GetIssueColumn(i)}: {result.GetIssueMessage(i)}");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/csv.hpp>
#include <godot_cpp/classes/data_table_schema.hpp>
#include <godot_cpp/classes/data_table_validation.hpp>

Ref<CSV> units = ResourceLoader::get_singleton()->load("res://csv/resources/units.csv");
Ref<DataTableSchema> schema = ResourceLoader::get_singleton()->load("res://csv/resources/units_schema.tres");
Ref<DataTableValidation> result = units->validate(schema);
for (int i = 0; i < result->get_issue_count(); i++) {
	UtilityFunctions::print("Row ", result->get_issue_row(i), ", column ", result->get_issue_column(i), ": ", result->get_issue_message(i));
}
```

For `units.csv` this prints three issues in row 3 (the ghost; rows count data rows from 0): `class` not in the enum (column 1), `hp` out of range (column 2) and `ranged` not a `bool` (column 3). A CSV maps columns to fields by header name, so the column order does not matter.

A schema can also be built in code. `create_from_data()` is the short form: each key is a field name, each value a `Variant.Type`, a `Dictionary` (a nested schema) or an `Array` with one element (a list); its fields are required.

**GDScript**
```gdscript
var schema := DataTableSchema.create_from_data({ "name": TYPE_STRING, "hp": TYPE_INT, "ranged": TYPE_BOOL })
schema.get_column("name").unique = true
schema.get_column("hp").set_range(1, 200)
var unit_class := DataTableColumn.new()
unit_class.name = &"class"
unit_class.set_enum_values(PackedStringArray(["warrior", "ranger", "caster"]))
schema.add_column(unit_class)
```

**C#**
```csharp
var schema = DataTableSchema.CreateFromData(new Godot.Collections.Dictionary
{
    { "name", (int)Variant.Type.String },
    { "hp", (int)Variant.Type.Int },
    { "ranged", (int)Variant.Type.Bool },
});
schema.GetColumn("name").Unique = true;
schema.GetColumn("hp").SetRange(1, 200);
var unitClass = new DataTableColumn { Name = "class" };
unitClass.SetEnumValues(["warrior", "ranger", "caster"]);
schema.AddColumn(unitClass);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/data_table_column.hpp>

Dictionary shape;
shape["name"] = Variant::STRING;
shape["hp"] = Variant::INT;
shape["ranged"] = Variant::BOOL;
Ref<DataTableSchema> schema = DataTableSchema::create_from_data(shape);
schema->get_column("name")->set_unique(true);
schema->get_column("hp")->set_range(1, 200);
Ref<DataTableColumn> unit_class;
unit_class.instantiate();
unit_class->set_column_name("class"); // Not set_name(): that is Resource's setter.
unit_class->set_enum_values(PackedStringArray({ "warrior", "ranger", "caster" }));
schema->add_column(unit_class);
```

## Lines, options and the result

Each issue has a kind, an English message and its position:

| Position | Meaning |
|---|---|
| `get_issue_field(i)` | Name of the key, column or attribute. |
| `get_issue_path(i)` | Keys and indices joined with `/`, such as `enemies/3/hp`. |
| `get_issue_row(i)` | 0-based record of the root list (CSV data row, header excluded). |
| `get_issue_column(i)` | 0-based CSV column. |
| `get_issue_line(i)` | 1-based text line (see below). |

A position that does not apply is `DataTableValidation.POSITION_NONE` (-1). `is_valid()` is `true` without issues; `get_invalid_rows()` returns each row with an issue once, sorted, for example to skip or highlight them. `get_issue_kind(i)` is one of `ISSUE_KIND_MISSING_COLUMN`, `UNKNOWN_COLUMN`, `TYPE_MISMATCH`, `OUT_OF_RANGE`, `NOT_IN_ENUM`, `PATTERN_MISMATCH`, `EMPTY_REQUIRED`, `DUPLICATE_KEY`, `PARSE_ERROR` and `INVALID_LOCALE` (in C# `DataTableValidation.IssueKind.MissingColumn` and so on).

A `DataTableValidationOptions` resource, passed as the last argument, changes how far the check goes. `null` means the defaults.

| Option | Default | Does |
|---|---|---|
| `max_issues` | `1000` | Stops after this many issues; `-1` keeps all. |
| `stop_on_first` | `false` | Stops at the first issue: a quick yes or no. |
| `keep_positions` | `false` | Fills the line of every issue; the text must be parsed with `parse(text, true)`. |

**GDScript**
```gdscript
var options := DataTableValidationOptions.new()
options.keep_positions = true
var units := CSV.new()
units.parse(FileAccess.get_file_as_string("res://csv/resources/units.csv"), true) # keep_text
var result := units.validate(schema, options)
print(result.get_issue_line(0)) # Prints 5
```

**C#**
```csharp
var options = new DataTableValidationOptions { KeepPositions = true };
var units = new Csv();
units.Parse(FileAccess.GetFileAsString("res://csv/resources/units.csv"), true); // keepText
DataTableValidation result = units.Validate(schema, options);
GD.Print(result.GetIssueLine(0)); // Prints 5
```

**C++ (GDExtension)**
```cpp
Ref<DataTableValidationOptions> options;
options.instantiate();
options->set_keep_positions(true);
Ref<CSV> units;
units.instantiate();
units->parse(FileAccess::get_file_as_string("res://csv/resources/units.csv"), true); // keep_text
Ref<DataTableValidation> result = units->validate(schema, options);
UtilityFunctions::print(result->get_issue_line(0)); // Prints 5
```

CSV lines are exact, also for quoted cells over several lines. For INI, TOML, YAML and XML the line is found from the keys of the path: exact with one key per line, approximate when keys share a line. JSON has no text in `schema.validate(data)`, so call `result.resolve_lines(text)` with the original text afterwards. A file with a syntax error gives one `ISSUE_KIND_PARSE_ERROR` with its line.

## Other formats

### Validate an INI file

The sections of an INI file are the fields of the root. To check every section with the same schema, use **Match Template** with a `Dictionary` field whose **Schema** describes a section.

**GDScript**
```gdscript
var section := DataTableColumn.new()
section.name = &"section"
section.type = TYPE_DICTIONARY
section.schema = DataTableSchema.create_from_data({ "hp": TYPE_INT, "name": TYPE_STRING })
var schema := DataTableSchema.new()
schema.extra_columns = DataTableSchema.EXTRA_COLUMN_POLICY_MATCH_TEMPLATE
schema.extra_column_template = section
var result := (load("res://data-schemas/resources/monsters.ini") as INI).validate(schema)
```

**C#**
```csharp
var section = new DataTableColumn
{
    Name = "section",
    Type = Variant.Type.Dictionary,
    Schema = DataTableSchema.CreateFromData(new Godot.Collections.Dictionary { { "hp", (int)Variant.Type.Int }, { "name", (int)Variant.Type.String } }),
};
var schema = new DataTableSchema { ExtraColumns = DataTableSchema.ExtraColumnPolicy.MatchTemplate, ExtraColumnTemplate = section };
DataTableValidation result = GD.Load<Ini>("res://data-schemas/resources/monsters.ini").Validate(schema);
```

**C++ (GDExtension)**
```cpp
Dictionary shape;
shape["hp"] = Variant::INT;
shape["name"] = Variant::STRING;
Ref<DataTableColumn> section;
section.instantiate();
section->set_column_name("section");
section->set_value_type(Variant::DICTIONARY);
section->set_schema(DataTableSchema::create_from_data(shape));
Ref<DataTableSchema> schema;
schema.instantiate();
schema->set_extra_columns(DataTableSchema::EXTRA_COLUMN_POLICY_MATCH_TEMPLATE);
schema->set_extra_column_template(section);
Ref<INI> monsters = ResourceLoader::get_singleton()->load("res://data-schemas/resources/monsters.ini");
Ref<DataTableValidation> result = monsters->validate(schema);
```

A section `[orc]` with `hp="strong"` and no `name` gives two issues, with the paths `orc` (missing `name`) and `orc/hp` (type mismatch).

### Validate JSON

JSON data is a plain `Variant`, so call `schema.validate(data)`. A JSON array of objects is a list of records: the index is the row, and **Unique** fields must differ across it. `int` fields accept JSON numbers without a fraction (`12` is the float `12.0`).

**GDScript**
```gdscript
var schema := DataTableSchema.create_from_data({ "name": TYPE_STRING, "hp": TYPE_INT, "drops": [TYPE_STRING] })
var text := FileAccess.get_file_as_string("res://json/resources/enemies.json")
var result := schema.validate(JSON.parse_string(text)["enemies"])
result.resolve_lines(text)
```

**C#**
```csharp
var schema = DataTableSchema.CreateFromData(new Godot.Collections.Dictionary
{
    { "name", (int)Variant.Type.String },
    { "hp", (int)Variant.Type.Int },
    { "drops", new Godot.Collections.Array { (int)Variant.Type.String } },
});
string text = FileAccess.GetFileAsString("res://json/resources/enemies.json");
DataTableValidation result = schema.Validate(Json.ParseString(text).AsGodotDictionary()["enemies"]);
result.ResolveLines(text);
```

**C++ (GDExtension)**
```cpp
Array drops;
drops.push_back(Variant::STRING);
Dictionary shape;
shape["name"] = Variant::STRING;
shape["hp"] = Variant::INT;
shape["drops"] = drops;
Ref<DataTableSchema> schema = DataTableSchema::create_from_data(shape);
String text = FileAccess::get_file_as_string("res://json/resources/enemies.json");
Ref<DataTableValidation> result = schema->validate(Dictionary(JSON::parse_string(text))["enemies"]);
result->resolve_lines(text);
```

The `enemies.json` of the [JSON](JSON) guide fails here: `drops` is required by the short form, and the Bat has none, plus a `flying` key the schema does not know. Set `required` to `false` on optional fields, or use **Allow** for extra keys. An unknown key is reported once per row that has it. Issues for a missing field have no text position, so they keep line -1 after `resolve_lines()`.

### Validate YAML and TOML

YAML and TOML parse to `Dictionary` trees, so their schemas look like JSON schemas, and `validate()` of the resource works as for CSV and INI: `(load("res://yaml/resources/enemies.yaml") as YAML).validate(schema, options)`.

### Validate XML

An XML root element is validated as a `Dictionary`: attributes and child elements are fields. Repeated children, and children whose field is an `Array`, become an `Array`. An element with neither attributes nor children is its text.

**GDScript**
```gdscript
var spawn := DataTableSchema.create_from_data({ "enemy": TYPE_STRING, "x": TYPE_INT, "y": TYPE_INT })
var spawns := DataTableColumn.new()
spawns.name = &"spawn"
spawns.type = TYPE_ARRAY
spawns.element_schema = spawn
var level := DataTableSchema.create_from_data({ "name": TYPE_STRING, "time": TYPE_INT, "music": TYPE_STRING })
level.add_column(spawns)
var result := (load("res://xml/resources/level.xml") as XML).validate(level)
```

**C#**
```csharp
var spawn = DataTableSchema.CreateFromData(new Godot.Collections.Dictionary
{
    { "enemy", (int)Variant.Type.String }, { "x", (int)Variant.Type.Int }, { "y", (int)Variant.Type.Int },
});
var level = DataTableSchema.CreateFromData(new Godot.Collections.Dictionary
{
    { "name", (int)Variant.Type.String }, { "time", (int)Variant.Type.Int }, { "music", (int)Variant.Type.String },
});
level.AddColumn(new DataTableColumn { Name = "spawn", Type = Variant.Type.Array, ElementSchema = spawn });
DataTableValidation result = GD.Load<Xml>("res://xml/resources/level.xml").Validate(level);
```

**C++ (GDExtension)**
```cpp
Dictionary spawn_shape;
spawn_shape["enemy"] = Variant::STRING;
spawn_shape["x"] = Variant::INT;
spawn_shape["y"] = Variant::INT;
Ref<DataTableColumn> spawns;
spawns.instantiate();
spawns->set_column_name("spawn");
spawns->set_value_type(Variant::ARRAY);
spawns->set_element_schema(DataTableSchema::create_from_data(spawn_shape));
Dictionary level_shape;
level_shape["name"] = Variant::STRING;
level_shape["time"] = Variant::INT;
level_shape["music"] = Variant::STRING;
Ref<DataTableSchema> level = DataTableSchema::create_from_data(level_shape);
level->add_column(spawns);
Ref<XML> file = ResourceLoader::get_singleton()->load("res://xml/resources/level.xml");
Ref<DataTableValidation> result = file->validate(level);
```

A `<spawn x="four">` gives one issue with the path `spawn/0/x`.

## Check all data files in one step

A tool script or a test runs every schema of the project against its files, the same lookup the editor does, so a broken table fails the build instead of a play session.

**GDScript**
```gdscript
@tool
extends EditorScript

func _run() -> void:
	var failed := 0
	for schema_path in ProjectSettings.get_setting("filesystem/data_tables/schema_files", PackedStringArray()):
		var schema := load(schema_path) as DataTableSchema
		for file_path in schema.file_patterns:
			if not ResourceLoader.exists(file_path): # Skips glob patterns; expand them as you need.
				continue
			var data := load(file_path) as TextDataFile
			if data == null:
				continue
			var result := data.validate(schema)
			for i in result.get_issue_count():
				printerr("%s: %s" % [file_path, result.get_issue_message(i)])
			failed += result.get_issue_count()
	print("%d issues" % failed)
```

**C#**
```csharp
using Godot;

[Tool]
public partial class CheckData : EditorScript
{
    public override void _Run()
    {
        int failed = 0;
        foreach (string schemaPath in (string[])ProjectSettings.GetSetting("filesystem/data_tables/schema_files", System.Array.Empty<string>()))
        {
            var schema = GD.Load<DataTableSchema>(schemaPath);
            foreach (string filePath in schema.FilePatterns)
            {
                if (!ResourceLoader.Exists(filePath) || ResourceLoader.Load(filePath) is not TextDataFile data)
                    continue;
                DataTableValidation result = data.Validate(schema);
                for (int i = 0; i < result.GetIssueCount(); i++)
                    GD.PrintErr($"{filePath}: {result.GetIssueMessage(i)}");
                failed += result.GetIssueCount();
            }
        }
        GD.Print($"{failed} issues");
    }
}
```

**C++ (GDExtension)**
```cpp
int check_data() {
	int failed = 0;
	PackedStringArray schema_files = ProjectSettings::get_singleton()->get_setting("filesystem/data_tables/schema_files", PackedStringArray());
	for (const String &schema_path : schema_files) {
		Ref<DataTableSchema> schema = ResourceLoader::get_singleton()->load(schema_path);
		for (const String &file_path : schema->get_file_patterns()) {
			if (!ResourceLoader::get_singleton()->exists(file_path)) { // Skips glob patterns.
				continue;
			}
			Ref<TextDataFile> data = ResourceLoader::get_singleton()->load(file_path);
			if (data.is_null()) {
				continue;
			}
			Ref<DataTableValidation> result = data->validate(schema);
			for (int i = 0; i < result->get_issue_count(); i++) {
				UtilityFunctions::printerr(file_path, ": ", result->get_issue_message(i));
			}
			failed += result->get_issue_count();
		}
	}
	return failed;
}
```

Rules a schema cannot say, such as "every drop must exist in the item table", go into the same result with `result.add_issue(kind, message, field, path, row)`.

## Schema from a resource

Game data often mirrors a resource class. Instead of writing the `DataTableSchema` by hand, generate it from the resource: one `DataTableColumn` per stored property, the same properties the text formats ([JSON](JSON), [INI](INI), [CSV](CSV), [XML](XML), [TOML](TOML), [YAML](YAML)) write. See [Data schemas](Data-Schemas) for validating with the result.

### In the editor

Select a `DataTableSchema` in the Inspector and press **Generate from Resource...**, then pick a Resource class (built-in or a script class). The **Columns** and **Extra Columns** are replaced (undoable). To start a new schema file from a class, use **New from Resource Class...** in the schema field of the Data Tables or Data Tree dock; **New from This Table** builds it from the shown table.

### In code

**GDScript**
```gdscript
var schema := DataTableSchema.create_from_resource(ItemData.new())
var result := schema.validate(JSON.parse_string(FileAccess.get_file_as_string("res://data/item.json")))
print(result.is_valid())
```

**C#**
```csharp
DataTableSchema schema = DataTableSchema.CreateFromResource(new ItemData());
DataTableValidation result = schema.Validate(Json.ParseString(FileAccess.GetFileAsString("res://data/item.json")));
GD.Print(result.IsValid());
```

**C++ (GDExtension)**
```cpp
Ref<ItemData> sample;
sample.instantiate();
Ref<DataTableSchema> schema = DataTableSchema::create_from_resource(sample);
```

### What the fields look like

| Property | Field |
|---|---|
| bool, int, float, String, math types, packed arrays | the same type |
| enum (`@export_enum`) | String with the names (`enums_as_names`, default); int field with `enums_as_names = false` |
| range hint | kept |
| built-in resource | Dictionary with a nested schema |
| `Array[ItemData]` | Array with `element_schema` |
| `Array[int]` | Array with `element_type` |
| resource saved in a file | String (the path) |

Fields are optional (the formats omit default values) and extra fields are allowed so the `type` marker passes. Nesting stops at 6 levels.

## Further

- **Limits:** line numbers of INI, JSON, TOML, YAML and XML issues are best effort; CSV lines are exact. `Object`, `RID`, `Callable` and `Signal` can't be field types. `unique` compares values within one list of records, not across files. Messages are in English. The editor uses only the first matching schema per file, and the size caps above.
- **Platforms:** `DataTableSchema`, `DataTableColumn`, `DataTableValidation` and `validate()` work everywhere, including the Web export: pure data code, no threads, no file access. The live check, the highlighters and the Data Tables dock are editor only. A compiled `pattern` is created on first use, so validate from one thread at a time per schema.
- **Related:** [CSV](CSV) (Data Tables dock, typed rows, translation checks), [JSON](JSON), [INI](INI), [XML](XML), [TOML](TOML), [YAML](YAML), [Text Serialization](Text-Serialization).
- Test project: [`data-schemas`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/data-schemas)
- Class reference: [DataTableSchema](Class-DataTableSchema), [DataTableColumn](Class-DataTableColumn), [DataTableValidation](Class-DataTableValidation), [DataTableValidationOptions](Class-DataTableValidationOptions), [TextDataFile](Class-TextDataFile).

Issues: #277, #278, #279, #280, #397
