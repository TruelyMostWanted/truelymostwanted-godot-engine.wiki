# Data File Inspector

Select a data file (`.csv`, `.json`, `.yaml`, `.toml`, `.ini`, `.xml`) in the FileSystem dock, and the Inspector shows a compact, read-only view of it instead of nested Array and Dictionary editors: a summary, the parse status, the issues of its [data schema](Data-Schemas), and a preview of the data. The same view appears for a format resource saved in a `.tres` or embedded in a scene. Editing stays in the text editor and in the CSV Table dock.

![Inspector of units.csv: summary, three schema issues, buttons and a table of four rows](images/CSV/insp-csv.png)

<!-- toc -->
**Contents**

1\. [What the view shows](#what-the-view-shows)<br>
2\. [Large files](#large-files)<br>
3\. [The data stays scriptable](#the-data-stays-scriptable)<br>
4\. [Platforms](#platforms)<br>
5\. [Further](#further)<br>
6\. [Measurements](#measurements)
<!-- /toc -->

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

XML is shown as elements instead of the stored dictionaries: the tag is the key, attributes are children named `@name`, text between elements is `#text`, and an element shows its text, or its attributes when it has no text.

![Inspector of level.xml: the level element with @name, @time, two spawn elements and music](images/XML/insp-xml.png)

## Large files

The view stays fast for big files because it creates only what is visible:

- The CSV preview reads the first 100 rows; the counts in the summary are one pass over the rows.
- The tree creates the top level only. Children are created when you open an entry, 200 at a time; the last entry `19 800 more...` shows the next 200 when you select it.
- A schema is checked automatically only for files up to 256 KiB. Larger files show `press Validate`, so opening them never waits for the check.
- The search walks the whole data once per search text, 0.3 s after the last key press.

## The data stays scriptable

The view only hides the editors. `data` and `header` are still stored and work from scripts:

**GDScript**
```gdscript
var units := CSV.new()
units.load("res://data/units.csv")
print("%d rows, %d columns" % [units.get_row_count(), units.get_column_count()])
print(units.header)

var enemies := load("res://data/enemies.json") as JSON
print(enemies.data["enemies"].size())
```

**C#**
```csharp
var units = new Csv();
units.Load("res://data/units.csv");
GD.Print($"{units.GetRowCount()} rows, {units.GetColumnCount()} columns");
GD.Print(string.Join(", ", units.Header));

var enemies = GD.Load<Json>("res://data/enemies.json");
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
	units->load("res://data/units.csv");
	UtilityFunctions::print(units->get_row_count(), " rows, ", units->get_column_count(), " columns");

	Ref<JSON> enemies = ResourceLoader::get_singleton()->load("res://data/enemies.json");
	Dictionary data = enemies->get_data();
	UtilityFunctions::print(Array(data["enemies"]).size());
}
```

## Platforms

Editor only (Windows, Linux, macOS, and the Android editor). Nothing changes at runtime, so exports, Web included, are not affected.

## Further

- The view is a viewer: edit data files as text ([CSV](CSV), [JSON](JSON), [YAML](YAML), [TOML](TOML), [INI](INI), [XML](XML)) or in the CSV Table dock.
- No class reference: the view has no API of its own. The formats: [TextDataFormat](Class-TextDataFormat), [CSV](Class-CSV), [JSON](Class-JSON), [YAML](Class-YAML), [TOML](Class-TOML), [INI](Class-INI), [XML](Class-XML).

Issues: #361; builds on #268, #277, #278, #279

## Measurements

Windows 11, editor build, 2026-11-27. `inspect_object()` builds the Inspector synchronously; best of 5 runs. Data sets: `units_20000.csv` (20,000 rows, 4 columns) and `deep.json` (20,000 objects, each nested 10 levels deep). Script: `godot-custom-build-project/godot-project/361-feature-data-file-inspector/scripts/gd/measure_inspector.gd`.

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
