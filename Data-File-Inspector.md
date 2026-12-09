# Data File Inspector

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

The dock that edits the file opens by itself: the [Data Tables dock](Data-Docks) for files with a table (CSV, arrays of dictionaries in JSON and YAML, arrays of tables in TOML, XML children of one tag, INI sections), the [INI Dock](INI-Dock) for INI files, the Localization Table for translation CSVs.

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

**Schema issues.** List a schema for the file in **Project Settings > Filesystem > Data > Schema Files** (see [Data Schemas](Data-Schemas)). The issues are listed in the status line of the [Data Tables dock](Data-Docks), where the bad cells are shown in red, not in the Inspector.

## Large files

The Inspector reads the file once for its row count and creates no tree or table, so a big file opens as fast as a small one. The docks show large tables in a virtualized table.

## The same data from code

The view only hides the editors. `data` and `header` are still stored and work from scripts:

**GDScript**
```gdscript
var units := CSV.new()
units.load("res://csv/resources/units.csv")
print("%d rows, %d columns" % [units.get_row_count(), units.get_column_count()])
print(units.header)

var enemies := load("res://json/resources/enemies.json") as JSON
print(enemies.data["enemies"].size())
```

**C#**
```csharp
var units = new Csv();
units.Load("res://csv/resources/units.csv");
GD.Print($"{units.GetRowCount()} rows, {units.GetColumnCount()} columns");
GD.Print(string.Join(", ", units.Header));

var enemies = GD.Load<Json>("res://json/resources/enemies.json");
GD.Print(enemies.Data.AsGodotDictionary()["enemies"].AsGodotArray().Count);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/csv.hpp>
#include <godot_cpp/classes/json.hpp>
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

void print_data() {
	Ref<CSV> units;
	units.instantiate();
	units->load("res://csv/resources/units.csv");
	UtilityFunctions::print(units->get_row_count(), " rows, ", units->get_column_count(), " columns");

	Ref<JSON> enemies = ResourceLoader::get_singleton()->load("res://json/resources/enemies.json");
	Dictionary data = enemies->get_data();
	UtilityFunctions::print(Array(data["enemies"]).size());
}
```

## A data check before the game starts

The [Data Tables dock](Data-Docks) marks the issues in the editor; a game calls `validate()` itself. This script runs the same check on `units.csv` and reads `enemies.json`. Row and column are 0-based (row 3 is `ghost`).

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var units := load("res://csv/resources/units.csv") as CSV
	var schema := load("res://csv/resources/units_schema.tres") as DataTableSchema
	var result := units.validate(schema)
	print("%d issues" % result.get_issue_count())
	for i in result.get_issue_count():
		print("row %d, column %d: %s" % [result.get_issue_row(i), result.get_issue_column(i), result.get_issue_message(i)])

	var enemies := load("res://json/resources/enemies.json") as JSON
	for enemy in enemies.data["enemies"]:
		print(enemy["name"], " ", enemy["hp"])
```

**C#**
```csharp
using Godot;

public partial class DataCheck : Node
{
    public override void _Ready()
    {
        var units = GD.Load<Csv>("res://csv/resources/units.csv");
        var schema = GD.Load<DataTableSchema>("res://csv/resources/units_schema.tres");
        DataTableValidation result = units.Validate(schema);
        GD.Print($"{result.GetIssueCount()} issues");
        for (int i = 0; i < result.GetIssueCount(); i++)
        {
            GD.Print($"row {result.GetIssueRow(i)}, column {result.GetIssueColumn(i)}: {result.GetIssueMessage(i)}");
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
#include <godot_cpp/classes/csv.hpp>
#include <godot_cpp/classes/data_table_schema.hpp>
#include <godot_cpp/classes/data_table_validation.hpp>
#include <godot_cpp/classes/json.hpp>
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

void check_data() {
	ResourceLoader *loader = ResourceLoader::get_singleton();
	Ref<CSV> units = loader->load("res://csv/resources/units.csv");
	Ref<DataTableSchema> schema = loader->load("res://csv/resources/units_schema.tres");
	Ref<DataTableValidation> result = units->validate(schema);
	UtilityFunctions::print(result->get_issue_count(), " issues");
	for (int i = 0; i < result->get_issue_count(); i++) {
		UtilityFunctions::print("row ", result->get_issue_row(i), ", column ", result->get_issue_column(i), ": ", result->get_issue_message(i));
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
3 issues
row 3, column 1: "class": "unknown" is not one of: warrior,ranger,caster.
row 3, column 2: "hp": 500 is outside the range 1.0 to 200.0.
row 3, column 3: "ranged" must be of type bool, not "maybe".
Slime 12.0
Bat 6.0
```

## DataTable

The Inspector of a `DataTable` shows `table_name`, `schema` and the row count, read-only. `row_name` and `columns` are hidden there. They stay in the API and in the saved file, and the [Data Tables dock](Data-Docks) edits them.

![DataTable Inspector and the Data Tables dock with a row added](images/Data-File-Inspector/data-table-inspector-row-added.png)

## Platforms

Editor only (Windows, Linux, macOS, and the Android editor). Nothing changes at runtime, so exports, Web included, are not affected.

## Further

- The view is a viewer: edit data files as text ([CSV](CSV), [JSON](JSON), [YAML](YAML), [TOML](TOML), [INI](INI), [XML](XML)), in the [Data Tables dock](Data-Docks) (tables), the [INI Dock](INI-Dock) or the Localization Table (translation CSVs).
- No class reference: the view has no API of its own. The formats: [TextDataFile](Class-TextDataFile), [CSV](Class-CSV), [JSON](Class-JSON), [YAML](Class-YAML), [TOML](Class-TOML), [INI](Class-INI), [XML](Class-XML); the check: [DataTableSchema](Class-DataTableSchema), [DataTableValidation](Class-DataTableValidation).
- Test project: [`data-file-inspector`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/data-file-inspector)

Issues: #361, #435, #464 (the Inspector shows only format and row count) (one inspector per format); builds on #268, #277, #278, #279, #424, #436

## Measurements

Missing: the numbers of the old Inspector views are not valid any more. The Inspector now only counts rows; re-measure before the PR (see the issue #464).
