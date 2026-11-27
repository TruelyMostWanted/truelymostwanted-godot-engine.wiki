# CSV

CSV is the format for tables: unit lists, item stats, level data and balance values that a designer edits in a spreadsheet. A `.csv` file imported with **Keep File** loads as a `CSV` resource, opens in the script editor and in the **CSV Table** dock, and can be checked cell by cell with a [data schema](Data-Schemas). For the other text formats, see [Text Serialization](Text-Serialization).

<!-- toc -->
**Contents**

1\. [Data CSV or translation CSV](#data-csv-or-translation-csv)<br>
2\. [In the editor](#in-the-editor)<br>
3\. [The data](#the-data)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [A unit roster with checked data](#a-unit-roster-with-checked-data)<br>
7\. [Translation CSVs in the dock](#translation-csvs-in-the-dock)<br>
8\. [Save your own resource as CSV](#save-your-own-resource-as-csv)<br>
9\. [Further](#further)
<!-- /toc -->

## Data CSV or translation CSV

The editor imports every `.csv` in `res://` as a translation by default (**CSV Translation** in the Import dock). For a data table, select the file in the FileSystem dock, choose **Keep File (exported as is)** as import mode in the Import dock and click **Reimport**. The file then ships unchanged in the PCK and loads as `CSV`.

If you forget, a table whose header has no locale column (`name,class,hp,ranged`) is not imported as a translation: you get one warning that names the file and its columns, instead of a bogus translation per column. In a real translation table, an invalid header cell is one error per file and an unknown language code one warning per file; prefix a column with `_` (`_notes`) to have it ignored.

## In the editor

Double-click `units.csv`: it opens in the script editor, and the **CSV Table** dock shows the same file at the bottom. In the text, columns cycle through six colors and delimiters have the symbol color. `units_schema.tres` is listed for this file, so the editor also checks the cells: the `ghost` row has an unknown class, too much `hp` and `maybe` for a `bool`, and the status line shows the first of the three issues.

![units.csv in the script editor: four units, the ghost row marked, status line "3 issues. Line 5: class: unknown is not one of: warrior,ranger,caster."](images/CSV/text-csv-units.png)

The **CSV Table** dock shows the same data as a table. With the schema, `class` is an option list, `ranged` a check box, and cells the schema rejects are red with the message as tooltip.

![CSV Table dock of units.csv: columns name, class, hp, ranged; the ghost row has red cells for class and hp](images/CSV/csv-table-dock.png)

Both editors stay in sync, and every table edit is one undo step:

| In the dock | Does |
|---|---|
| Double-click a cell | Edits it; Enter or a click elsewhere commits. |
| **Add Row**, **Insert Row**, **Remove Rows** | Change the rows (insert goes before the selected row). |
| **Ctrl+C**, **Ctrl+V** | Copy and paste tab-separated blocks, the format of spreadsheets; a paste past the last row appends rows. |
| **Schema** | Picks another schema for this session (not saved). |
| **Previous**, **Next** | Pages of 500 rows, so files with 100 000 rows stay fast. |
| **Save** | Saves the file. |

Text that does not parse makes the table read-only until it parses again.

Select the file once instead of double-clicking, and the Inspector shows a compact view of it: the summary `CSV: 4 rows, 4 columns`, the schema result `Parsed. Schema units_schema.tres: 3 issues.` with the three issues below (double-click one to open its line), and the first 100 rows as a read-only table with row numbers and the header as column titles. A bigger file ends with a line such as `19900 more rows`. **Open as Text** opens the script editor, **Open in Table** the CSV Table dock, **Validate** checks the schema again. The stored `header` and `data` are hidden in this view; **Raw Properties** shows their editors. More in [Data File Inspector](Data-File-Inspector).

![Inspector of units.csv: summary CSV: 4 rows, 4 columns, three schema issues, the buttons Open as Text, Open in Table and Validate, and a table with the rows knight, archer, mage and ghost](images/CSV/insp-csv.png)

## The data

`CSV` is a [TextDataFormat](Class-TextDataFormat) resource. `data` is an `Array` of rows, each a `PackedStringArray`; the first line is the `header` and not part of `data`. Cells are always `String`s, there is no type guessing (`007` stays `"007"`). Columns are `int` indices; `find_column(name)` resolves a header name. In C#, the class is called `Csv`.

To read typed values, give a [DataSchema](Data-Schemas): `get_typed_row()` returns a `Dictionary` with an `int` for `hp` and a `bool` for `ranged`, `get_typed_column()` a packed array, `append_typed_row()` writes typed values back.

## The file

The `units.csv` of this page:

```csv
name,class,hp,ranged
knight,warrior,100,false
archer,ranger,60,true
mage,caster,45,true
ghost,unknown,500,maybe
```

Cells that contain the delimiter, a double quote, a line break or leading or trailing spaces are written in double quotes, and a quote inside is doubled (`""`). The delimiter is [SerializerOptions](Class-SerializerOptions) `csv_delimiter` (one character: `,`, `;` or a tab), set per file with `options` or for the project in `filesystem/resources/text_formats/csv_delimiter`. Spreadsheets in many locales save with `;`.

## Using the API

**GDScript**
```gdscript
var units := load("res://data/units.csv") as CSV
var hp := units.find_column("hp")
for row in units.get_row_count():
	print(units.get_cell(row, 0), ": ", units.get_cell(row, hp).to_int(), " hp")
print(units.get_row_as_dictionary(1)) # Prints { "name": "archer", "class": "ranger", "hp": "60", "ranged": "true" }

var schema := load("res://data/units_schema.tres") as DataSchema
var archer := units.get_typed_row(1, schema)
print(archer["hp"] + 10) # Prints 70: hp is an int now
```

**C#**
```csharp
var units = GD.Load<Csv>("res://data/units.csv");
int hp = units.FindColumn("hp");
for (int row = 0; row < units.GetRowCount(); row++)
    GD.Print(units.GetCell(row, 0), ": ", units.GetCell(row, hp).ToInt(), " hp");

var schema = GD.Load<DataSchema>("res://data/units_schema.tres");
Godot.Collections.Dictionary archer = units.GetTypedRow(1, schema);
GD.Print((int)archer["hp"] + 10); // Prints 70
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/csv.hpp>
#include <godot_cpp/classes/data_schema.hpp>

Ref<CSV> units = ResourceLoader::get_singleton()->load("res://data/units.csv");
int hp = units->find_column("hp");
for (int row = 0; row < units->get_row_count(); row++) {
	UtilityFunctions::print(units->get_cell(row, 0), ": ", units->get_cell(row, hp).to_int(), " hp");
}

Ref<DataSchema> schema = ResourceLoader::get_singleton()->load("res://data/units_schema.tres");
Dictionary archer = units->get_typed_row(1, schema);
UtilityFunctions::print(int(archer["hp"]) + 10); // Prints 70
```

To change a table, use `set_cell()`, `set_row()`, `append_row()`, `insert_row()` and `remove_row()` on an instance you loaded from `user://` with `load(path)`, then `save(path)`. `get_cells()` and `set_cells()` read and write blocks of cells; with a tab delimiter and no header, `CSV.stringify()` and `CSV.parse_string()` turn a block into spreadsheet text and back, as the dock's copy and paste does.

For text you already have, `CSV.parse_string(text)` returns an `Array` of `Dictionary` keyed by column name (an `Array` of `PackedStringArray` with `csv_headers = false`), and `CSV.stringify(rows)` writes rows back. `parse()` on an instance returns an error code; for `a,b\n1,"open` the message is `Line 2: the quoted cell is not closed.`

## A unit roster with checked data

The game builds its unit list from the table at start and refuses rows that fail the schema, so a typo in the spreadsheet never reaches a battle.

**GDScript**
```gdscript
extends Node

var units: Array[Dictionary] = []

func _ready() -> void:
	var table := load("res://data/units.csv") as CSV
	var schema := load("res://data/units_schema.tres") as DataSchema
	var check := table.validate(schema)
	var bad_rows := check.get_invalid_rows()
	for i in check.get_issue_count():
		push_warning("units.csv row %d: %s" % [check.get_issue_row(i) + 1, check.get_issue_message(i)])
	for row in table.get_row_count():
		if not bad_rows.has(row):
			units.append(table.get_typed_row(row, schema))
	print(units.size(), " units") # Prints 3 units: the ghost row is left out
```

**C#**
```csharp
using Godot;
using System.Collections.Generic;
using System.Linq;

public partial class Roster : Node
{
    public List<Godot.Collections.Dictionary> Units { get; } = new();

    public override void _Ready()
    {
        var table = GD.Load<Csv>("res://data/units.csv");
        var schema = GD.Load<DataSchema>("res://data/units_schema.tres");
        DataValidation check = table.Validate(schema);
        var badRows = check.GetInvalidRows();
        for (int i = 0; i < check.GetIssueCount(); i++)
            GD.PushWarning($"units.csv row {check.GetIssueRow(i) + 1}: {check.GetIssueMessage(i)}");
        for (int row = 0; row < table.GetRowCount(); row++)
        {
            if (!badRows.Contains(row))
                Units.Add(table.GetTypedRow(row, schema));
        }
        GD.Print(Units.Count, " units"); // Prints 3 units
    }
}
```

**C++ (GDExtension)**
```cpp
void Roster::_ready() {
	Ref<CSV> table = ResourceLoader::get_singleton()->load("res://data/units.csv");
	Ref<DataSchema> schema = ResourceLoader::get_singleton()->load("res://data/units_schema.tres");
	Ref<DataValidation> check = table->validate(schema);
	PackedInt32Array bad_rows = check->get_invalid_rows();
	for (int i = 0; i < check->get_issue_count(); i++) {
		UtilityFunctions::push_warning("units.csv row ", check->get_issue_row(i) + 1, ": ", check->get_issue_message(i));
	}
	for (int row = 0; row < table->get_row_count(); row++) {
		if (!bad_rows.has(row)) {
			units.push_back(table->get_typed_row(row, schema));
		}
	}
}
```

## Translation CSVs in the dock

To use a translation CSV as a table at runtime, or to convert it to the compact `.lcat` format, see [Localization Catalogs](Localization-Catalogs).

A CSV imported as a translation opens in the dock too, in translation mode. It marks the empty locale cells of a message row (missing translations), invalid and unknown locale columns, repeated `?context` or `?plural` columns and a key used twice in the same context. The status line counts the missing translations per locale, for example `de: 1, fr: 2`. Columns starting with `_` are ignored, as in the importer. Such a file has no shared resource, so the table refuses edits while the text editor has unsaved text: save the text first.

The same check runs in code with `validate_translation()`, for example in a build step:

**GDScript**
```gdscript
var ui := CSV.new()
ui.load("res://translations/ui.csv")
var check := ui.validate_translation()
for i in check.get_issue_count():
	if check.get_issue_kind(i) == DataValidation.ISSUE_KIND_EMPTY_REQUIRED:
		print("Missing ", check.get_issue_field(i), " in row ", check.get_issue_row(i))
```

**C#**
```csharp
var ui = new Csv();
ui.Load("res://translations/ui.csv");
DataValidation check = ui.ValidateTranslation();
for (int i = 0; i < check.GetIssueCount(); i++)
{
    if (check.GetIssueKind(i) == DataValidation.IssueKind.EmptyRequired)
        GD.Print("Missing ", check.GetIssueField(i), " in row ", check.GetIssueRow(i));
}
```

**C++ (GDExtension)**
```cpp
Ref<CSV> ui;
ui.instantiate();
ui->load("res://translations/ui.csv");
Ref<DataValidation> check = ui->validate_translation();
for (int i = 0; i < check->get_issue_count(); i++) {
	if (check->get_issue_kind(i) == DataValidation::ISSUE_KIND_EMPTY_REQUIRED) {
		UtilityFunctions::print("Missing ", check->get_issue_field(i), " in row ", check->get_issue_row(i));
	}
}
```

For a missing translation, `get_issue_field()` is the locale column. A file without any known language code (a data table) gives one `ISSUE_KIND_INVALID_LOCALE` per unknown column and one for the table itself (three issues for `name,health,speed`), and no row checks.

## Save your own resource as CSV

A resource fits CSV when it has exactly one typed array of flat records, for example `@export var entries: Array[Item]`: every record becomes a row, every stored property a column. A CSV file has no room for a type marker, so load it with the class name as type hint. `ResourceTextSerializer.can_serialize()` tells you whether a resource fits.

**GDScript**
```gdscript
# class_name ItemTable extends Resource
# @export var entries: Array[Item] = []
if ResourceTextSerializer.can_serialize(table, ResourceTextSerializer.FORMAT_CSV):
	ResourceSaver.save(table, "user://items.csv")
var loaded := ResourceLoader.load("user://items.csv", "ItemTable") as ItemTable
```

**C#**
```csharp
if (ResourceTextSerializer.CanSerialize(table, ResourceTextSerializer.Format.Csv))
    ResourceSaver.Save(table, "user://items.csv");
var loaded = ResourceLoader.Load<ItemTable>("user://items.csv", "ItemTable");
```

**C++ (GDExtension)**
```cpp
if (ResourceTextSerializer::get_singleton()->can_serialize(table, ResourceTextSerializer::FORMAT_CSV)) {
	ResourceSaver::get_singleton()->save(table, "user://items.csv");
}
Ref<ItemTable> loaded = ResourceLoader::get_singleton()->load("user://items.csv", "ItemTable");
```

`user://items.csv` with a sword and a potion (the `Item` class is in [Text Serialization](Text-Serialization#compare-the-formats)):

```csv
name,count,weight,rarity,offset,code
Sword,1,0.5,Epic,"0.5, -2.0",007
Potion,3,0.5,Common,"0.0, 0.0",
```

Enums are written by name, vectors as one quoted cell. Without the type hint, the file loads as `CSV`.

## Further

- **Limits:** cells are text; types come from a schema. A table resource fits only one typed array of flat records. The dock pages instead of scrolling, has no find, no frozen key column and no row moving, and edits cells that are not `bool` or enum as text.
- **Platforms:** the `CSV` class, `validate()`, `validate_translation()`, `get_cells()` and `set_cells()` work everywhere, including the Web export. The CSV Table dock is editor only. `res://` is read-only in exported games; save to `user://` (IndexedDB on the Web).
- **Related:** [Data Schemas](Data-Schemas), [SQLite](SQLite) (for tables the game writes a lot), [Text Serialization](Text-Serialization).
- Class reference: [CSV](Class-CSV), [TextDataFormat](Class-TextDataFormat), [SerializerOptions](Class-SerializerOptions), [DataSchema](Class-DataSchema), [DataValidation](Class-DataValidation).

Issues: #5, #73, #268, #277, #278, #279, #280, #281
