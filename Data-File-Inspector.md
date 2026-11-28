# Data File Inspector

Click a data file (`.csv`, `.tsv`, `.json`, `.yaml`, `.yml`, `.toml`, `.ini`, `.cfg`, `.xml`) in the FileSystem dock and the Inspector shows a compact, read-only view of it: a summary, the parse status, the issues of its [data schema](Data-Schemas) and a preview of the data, instead of nested Array and Dictionary editors. The same view appears for a format resource saved in a `.tres` or embedded in a scene. Editing stays in the text editor and in the CSV Table dock ([CSV](CSV)).

The examples use `json/resources/enemies.json` and `csv/resources/units.csv` of the [test project](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project), and `broken.json` from its folder [`data-file-inspector`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/data-file-inspector).

<!-- toc -->
**Contents**

1\. [Open a file](#open-a-file)<br>
2\. [What the view shows](#what-the-view-shows)<br>
3\. [Search, errors and the CSV table](#search-errors-and-the-csv-table)<br>
4\. [Large files](#large-files)<br>
5\. [The same data from code](#the-same-data-from-code)<br>
6\. [A data check before the game starts](#a-data-check-before-the-game-starts)<br>
7\. [Platforms](#platforms)<br>
8\. [Further](#further)<br>
9\. [Measurements](#measurements)
<!-- /toc -->

## Open a file

1. Open the **FileSystem** dock and click a data file once, here `enemies.json`.

   ![FileSystem dock with the folder json/resources opened and enemies.json selected](images/Data-File-Inspector/filesystem-data.png)

2. Look at the **Inspector**. The summary says what the file is, the status says whether it parsed, and the tree shows the data.

   ![Inspector of enemies.json: summary JSON Dictionary with 2 keys, Parsed, buttons Open as Text and Validate, a search field and a tree with enemies and boss](images/JSON/insp-json.png)

3. Click the arrow next to `enemies` to open it. Children are created when you open an entry, so even a huge file stays fast.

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
| Summary | The format class and its counts: `CSV: 4 rows, 4 columns`, `INI: 2 sections, 6 keys`, `XML: Root element <level>, 3 child nodes`, `JSON: Dictionary, 2 keys`. |
| Status | `Parsed.`, or the parse error with line and column in red. With a schema listed for the file (project setting `filesystem/data/schema_files`): `Matches schema units_schema.tres.` or the number of issues, with the issues listed below. Double-click an issue to open its line in the script editor. |
| Buttons | **Open as Text** opens the file in the script editor. **Open in Table** (CSV) opens the CSV Table dock. **Validate** checks the data against the schema again. |
| CSV preview | The first 100 rows as a table: row numbers, the header as column titles (column numbers without a header), column widths from the content, at most 32 columns. A line below says how many rows and columns are not shown. |
| Tree (JSON, YAML, TOML, INI, XML) | The columns Key, Type and Value. A Dictionary shows `5 keys`, an Array `2 items`; click the arrow to open it. Long values are cut at 200 characters; the tooltip shows the cell. |
| Search | Above the tree: shows only the entries whose key or value contains the text (not case-sensitive), with their parents opened, at most 100 matches. Clear the field to browse again. |
| Raw Properties | Shows the default editors of the stored properties too (`data`, and `header` of CSV), for debugging or to edit a format resource in a `.tres`. The setting holds for all data files until the editor closes. |

## Search, errors and the CSV table

**Search.** Type into the field above the tree; only matching entries stay, with their parents opened.

![The search field with slime typed: enemies, entry 0 and its name Slime are shown, 1 match](images/Data-File-Inspector/insp-json-search.png)

**A broken file.** A parse error shows in red with line and column, and the tree stays empty. **Open as Text** opens the file in the script editor at the file.

![Inspector of broken.json: Parse error at line 4, Expected a comma, buttons Open as Text and Validate, an empty tree](images/Data-File-Inspector/insp-json-broken.png)

**Schema issues.** List a schema for the file in **Project Settings > Filesystem > Data > Schema Files** (see [Data Schemas](Data-Schemas)); the status line then says `Matches schema ...` or lists the issues. This `units.csv` has three bad values in the last row. Double-click an issue to open the line in the script editor, fix it and press **Validate**.

```text
name,class,hp,ranged
knight,warrior,100,false
archer,ranger,60,true
mage,caster,45,true
ghost,unknown,500,maybe
```

![Inspector of units.csv: summary CSV 4 rows 4 columns, Schema units_schema.tres 3 issues, buttons Open as Text, Open in Table and Validate, three issues and a table with four rows](images/Data-File-Inspector/insp-csv.png)

**Open in Table** (CSV only) opens the same file in the CSV Table dock, with the bad cells in red.

![CSV Table dock with units.csv, the bad cells in red](images/CSV/csv-table-dock.png)

**XML** is shown as elements instead of the stored dictionaries: the tag is the key, attributes are children named `@name`, text between elements is `#text`, and an element shows its text, or its attributes when it has no text.

![Inspector of level.xml: the level element with @name, @time, two spawn elements and music](images/Data-File-Inspector/insp-xml.png)

## Large files

The view stays fast for big files because it creates only what is visible:

- The CSV preview reads the first 100 rows; the counts in the summary are one pass over the rows.
- The tree creates the top level only. Children are created when you open an entry, 200 at a time; the last entry `19 800 more...` shows the next 200 when you select it.
- A schema is checked automatically only for files up to 256 KiB. Larger files show `press Validate`, so opening them never waits for the check.
- The search walks the whole data once per search text, 0.3 s after the last key press.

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

The Inspector marks the issues in the editor; a game calls `validate()` itself. This script runs the same check on `units.csv` and reads `enemies.json`. Row and column are 0-based (row 3 is `ghost`).

**GDScript**
```gdscript
extends Node

func _ready() -> void:
	var units := load("res://csv/resources/units.csv") as CSV
	var schema := load("res://csv/resources/units_schema.tres") as DataSchema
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
        var schema = GD.Load<DataSchema>("res://csv/resources/units_schema.tres");
        DataValidation result = units.Validate(schema);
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
#include <godot_cpp/classes/data_schema.hpp>
#include <godot_cpp/classes/data_validation.hpp>
#include <godot_cpp/classes/json.hpp>
#include <godot_cpp/classes/resource_loader.hpp>
#include <godot_cpp/variant/utility_functions.hpp>

using namespace godot;

void check_data() {
	ResourceLoader *loader = ResourceLoader::get_singleton();
	Ref<CSV> units = loader->load("res://csv/resources/units.csv");
	Ref<DataSchema> schema = loader->load("res://csv/resources/units_schema.tres");
	Ref<DataValidation> result = units->validate(schema);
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

## Platforms

Editor only (Windows, Linux, macOS, and the Android editor). Nothing changes at runtime, so exports, Web included, are not affected.

## Further

- The view is a viewer: edit data files as text ([CSV](CSV), [JSON](JSON), [YAML](YAML), [TOML](TOML), [INI](INI), [XML](XML)) or in the CSV Table dock; INI files also in the [INI Dock](INI-Dock).
- No class reference: the view has no API of its own. The formats: [TextDataFormat](Class-TextDataFormat), [CSV](Class-CSV), [JSON](Class-JSON), [YAML](Class-YAML), [TOML](Class-TOML), [INI](Class-INI), [XML](Class-XML); the check: [DataSchema](Class-DataSchema), [DataValidation](Class-DataValidation).
- Test project: [`data-file-inspector`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/data-file-inspector)

Issues: #361; builds on #268, #277, #278, #279

## Measurements

Windows 11, editor build, 2026-11-27. `inspect_object()` builds the Inspector synchronously; best of 5 runs. Data sets: `units_20000.csv` (20,000 rows, 4 columns) and `deep.json` (20,000 objects, each nested 10 levels deep). Script: `godot-custom-build-project/godot-project/data-file-inspector/scripts/gd/measure_inspector.gd`.

| File | Inspector built (ms) | Until the next frame (ms) | Before #361 (ms) |
|---|---|---|---|
| `units_20000.csv` | 24.9 | 38.1 | – (CSV was no resource yet) |
| `deep.json` | 5.3 | 9.2 | 5.2 (collapsed Dictionary editor) |
| `units.csv` (4 rows) | 6.3 | 11.6 | – |
| `enemies.json` | 5.7 | 9.8 | 5.7 |
| `level.xml` | 6.2 | 10.8 | – |

- **Big files stay fast:** the table preview shows only the first rows and the tree builds one page at a time, so 20,000 rows open in 25 ms.
- **The same speed as before for JSON**, but with a readable tree instead of nested Array and Dictionary editors.
- Pure logic (unit test `[DataFileTreeAdapter] Big data`): column widths of 20,000 rows 12–27 µs, first tree page of 20,000 deep objects 144–234 µs.
