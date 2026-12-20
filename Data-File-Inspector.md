# Data File Inspector

> [!IMPORTANT]
> **VERSION:** [0.2.0](Whats-New-0.2.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#361](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/361) [!366](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/366)

Click a data file (`.csv`, `.tsv`, `.json`, `.yaml`, `.yml`, `.toml`, `.ini`, `.cfg`, `.xml`) in the FileSystem dock and the Inspector shows a read-only summary: the format and the row count, such as `JSON: 2 rows`. A file that cannot be parsed shows the parse error instead. The Inspector has no tree, table, search or Validate button; browse and edit the data in the docks ([Data Tree and Data Table](Data-Docks), [Database](Data-Docks#databases)).

The examples use `json/resources/enemies.json` and `csv/resources/units.csv` (under `minimal-test-projects/`) of the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/guides), and `broken.json` from its folder [`data-file-inspector`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/data-file-inspector).

<!-- toc -->
**Contents**

1\. [Open a file](#open-a-file)<br>
2\. [What the view shows](#what-the-view-shows)<br>
3\. [Per format](#per-format)<br>
4\. [Errors](#errors)<br>
5\. [Large files](#large-files)<br>
6\. [The same data from code](#the-same-data-from-code)<br>
7\. [A data check before the game starts](#a-data-check-before-the-game-starts)<br>
8\. [DataTable](#datatable)<br>
9\. [Platforms](#platforms)<br>
10\. [Further](#further)<br>
11\. [Measurements](#measurements)
<!-- /toc -->

## Open a file

1. Open the **FileSystem** dock and click a data file once, here `enemies.json`.

   ![FileSystem dock with the folder json/resources opened and enemies.json selected](images/Data-File-Inspector/filesystem-data.png)

2. Look at the **Inspector**. It shows the format and the row count, `JSON: 2 rows`, and the status says whether the file parsed.

   ![Inspector of enemies.json: JSON, 2 rows](images/Data-File-Inspector/inspector-json-rows.png)

The file is an ordinary text file, nothing is imported or generated:

```json
{
	"enemies": [
		{ "name": "Slime", "hp": 12, "speed": 1.5, "drops": ["gel"] },
		{ "name": "Bat", "hp": 6, "speed": 4.0, "flying": true }
	],
	"boss": null
}
```

## What the view shows

| Part | Shows |
|---|---|
| Summary | The format and the row count, read-only: `CSV: 4 rows`, `JSON: 2 rows`. What a row is per format: see [Per format](#per-format). |
| Status | `Parsed.`, or the parse error with line and message in red. The Inspector does not change the file. |

## Per format

Every format shows the same two lines; only the row is different:

- **CSV, TSV**: one row per data row; the header is not counted (`CSV: 4 rows`).
- **INI, CFG**: one row per section, and one per key outside a section.
- **XML**: one row per child node of the root element.
- **JSON**: one row per top-level entry of the value.
- **YAML**: one row per document (`---`).
- **TOML**: one row per top-level key or table.

The dock that edits the file opens by itself: the [Data Tables dock](Data-Docks) for files with a table (CSV, arrays of dictionaries in JSON and YAML, arrays of tables in TOML, XML children of one tag, INI sections), the [Tree dock](Data-Docks#tree-dock) for any file as a tree, the Localization Table for translation CSVs.

For this TOML file the summary is `TOML: 3 rows` (`title`, `server` and `unit`):

```toml
title = "Game"

[server]
port = 8080

[[unit]]
name = "knight"

[[unit]]
name = "archer"
```

## Errors

**A broken file.** A parse error shows in red with line and message instead of the row count. Double-click the error to open the file in the script editor at that line.

**Layout issues.** A [DataLayout](Class-DataLayout) types the columns of a table. The status line of the [Data Tables dock](Data-Docks) lists the issues, and the bad cells are shown in red, not in the Inspector. From code, `DataTable.validate()` returns them, see below.

## Large files

The Inspector reads the file once for its row count and creates no tree or table, so a big file opens as fast as a small one. The docks show large tables in a virtualized table.

## The same data from code

The view shows a summary only. The data is read from scripts with the deserializer of the format, or from the `data` of `JSON`:

**GDScript**
```gdscript
var records: Array = CSVDeserializer.deserialize_from_file("res://csv/resources/units.csv")
print("%d rows, %d columns" % [records.size(), records[0].size()])
print(records[0].keys())

var enemies := load("res://json/resources/enemies.json") as JSON
print(enemies.data["enemies"].size())
```

**C#**
```csharp
var records = CsvDeserializer.DeserializeFromFile("res://csv/resources/units.csv").AsGodotArray();
GD.Print($"{records.Count} rows, {records[0].AsGodotDictionary().Count} columns");
GD.Print(string.Join(", ", records[0].AsGodotDictionary().Keys));

var enemies = GD.Load<Json>("res://json/resources/enemies.json");
GD.Print(enemies.Data.AsGodotDictionary()["enemies"].AsGodotArray().Count);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/csv_deserializer.hpp>
#include <godot_cpp/classes/json.hpp>
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

void print_data() {
	Array records = CSVDeserializer::deserialize_from_file("res://csv/resources/units.csv");
	Dictionary first = records[0];
	UtilityFunctions::print(records.size(), " rows, ", first.size(), " columns");

	Ref<JSON> enemies = ResourceLoader::get_singleton()->load("res://json/resources/enemies.json");
	Dictionary data = enemies->get_data();
	UtilityFunctions::print(Array(data["enemies"]).size());
}
```

## A data check before the game starts

The [Data Tables dock](Data-Docks) marks the issues in the editor; a game calls `validate()` itself. This script makes a table of `units.csv`, gives it a [DataLayout](Class-DataLayout) with the column types, and checks the key column. It also reads `enemies.json`.

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var records: Array = CSVDeserializer.deserialize_from_file("res://csv/resources/units.csv")
	var table := DataTable.create_from_records(records)
	table.layout = load("res://csv/resources/units_schema.tres") as DataLayout
	table.key_column = &"name"
	var result: DataResult = table.validate()
	print("%d issues" % result.get_warnings().size())
	for warning in result.get_warnings():
		print(warning)

	var enemies := load("res://json/resources/enemies.json") as JSON
	for enemy: Dictionary in enemies.data["enemies"]:
		print(enemy["name"], " ", enemy["hp"])
```

**C#**
```csharp
using Godot;

public partial class DataCheck : Node
{
    public override void _Ready()
    {
        var records = CsvDeserializer.DeserializeFromFile("res://csv/resources/units.csv");
        var table = DataTable.CreateFromRecords(records.AsGodotArray());
        table.Layout = GD.Load<DataLayout>("res://csv/resources/units_schema.tres");
        table.KeyColumn = "name";
        DataResult result = table.Validate();
        string[] warnings = result.GetWarnings();
        GD.Print($"{warnings.Length} issues");
        foreach (string warning in warnings)
        {
            GD.Print(warning);
        }

        var enemies = GD.Load<Json>("res://json/resources/enemies.json");
        foreach (Variant enemy in enemies.Data.AsGodotDictionary()["enemies"].AsGodotArray())
        {
            var e = enemy.AsGodotDictionary();
            GD.Print(e["name"], " ", e["hp"]);
        }
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/csv_deserializer.hpp>
#include <godot_cpp/classes/data_layout.hpp>
#include <godot_cpp/classes/data_result.hpp>
#include <godot_cpp/classes/data_table.hpp>
#include <godot_cpp/classes/json.hpp>
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

void check_data() {
	ResourceLoader *loader = ResourceLoader::get_singleton();
	Array records = CSVDeserializer::deserialize_from_file("res://csv/resources/units.csv");
	Ref<DataTable> table = DataTable::create_from_records(records);
	table->set_layout(loader->load("res://csv/resources/units_schema.tres"));
	table->set_key_column("name");
	Ref<DataResult> result = table->validate();
	PackedStringArray warnings = result->get_warnings();
	UtilityFunctions::print(warnings.size(), " issues");
	for (int i = 0; i < warnings.size(); i++) {
		UtilityFunctions::print(warnings[i]);
	}

	Ref<JSON> enemies = loader->load("res://json/resources/enemies.json");
	Array list = Dictionary(enemies->get_data())["enemies"];
	for (int i = 0; i < list.size(); i++) {
		Dictionary enemy = list[i];
		UtilityFunctions::print(enemy["name"], " ", enemy["hp"]);
	}
}
```

Output:

```text
WARNING: 1 cells of the table do not convert to the new type of their column.
0 issues
Slime 12.0
Bat 6.0
```

Assigning the layout converts the cells to the column types. The cell `"maybe"` in the `bool` column `ranged` does not convert: it becomes absent, and the engine prints the warning. `validate()` checks the key column (`name`): an empty or repeated key is one entry in `get_warnings()`.

## DataTable

The Inspector of a `DataTable` shows `table_name`, `layout` and the row count, read-only. `row_name` and `columns` are hidden there. They stay in the API and in the saved file, and the [Data Tables dock](Data-Docks) edits them.

![DataTable Inspector and the Data Tables dock with a row added](images/Data-File-Inspector/data-table-inspector-row-added.png)

## Platforms

Editor only (Windows, Linux, macOS, and the Android editor). Nothing changes at runtime, so exports, Web included, are not affected.

## Further

- The view is a viewer: edit data files as text ([CSV](CSV), [JSON](JSON), [YAML](YAML), [TOML](TOML), [INI](INI), [XML](XML)), in the [Data Tables dock](Data-Docks) (tables), the [Tree dock](Data-Docks#tree-dock) or the Localization Table (translation CSVs).
- No class reference: the view has no API of its own. The formats: [CSV](Class-CSV), [JSON](Class-JSON), [YAML](Class-YAML), [TOML](Class-TOML), [INI](Class-INI), [XML](Class-XML); the check: [DataTable](Class-DataTable), [DataLayout](Class-DataLayout), [DataResult](Class-DataResult).
- Test project: [`data-file-inspector`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/data-file-inspector)

Issues: #361, #435, #464 (the Inspector shows only format and row count) (one inspector per format); builds on #268, #277, #278, #279, #424, #436

## Measurements

Missing: the numbers of the old Inspector views are not valid any more. The Inspector now only counts rows; re-measure before the PR (see the issue #464).
