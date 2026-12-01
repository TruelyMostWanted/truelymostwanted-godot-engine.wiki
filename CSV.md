# CSV

CSV is the format for tables: unit lists, item stats, level data and balance values that a designer edits in a spreadsheet. A `.csv` (or tab-separated `.tsv`) file loads as a `CSV` resource, opens in the script editor and in the **CSV Table** dock, and can be checked cell by cell with a [data schema](Data-Schemas). For the other text formats, see [Text Serialization](Text-Serialization).

To follow along, open the folder [`csv`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/csv) of the test project: `resources/units.csv` and `units_schema.tres` are the table and schema of this page, `resources/ui.csv` the translation table, and `scenes/example_gd.tscn` runs the snippets below.

<!-- toc -->
**Contents**

1\. [Data CSV or translation CSV](#data-csv-or-translation-csv)<br>
2\. [In the editor](#in-the-editor)<br>
3\. [The data](#the-data)<br>
4\. [The file](#the-file)<br>
5\. [Using the API](#using-the-api)<br>
6\. [Add and remove columns](#add-and-remove-columns)<br>
7\. [Large files](#large-files)<br>
8\. [A unit roster with checked data](#a-unit-roster-with-checked-data)<br>
9\. [Translation CSVs in the dock](#translation-csvs-in-the-dock)<br>
10\. [Save your own resource as CSV](#save-your-own-resource-as-csv)<br>
11\. [Further](#further)<br>
12\. [Measurements](#measurements)
<!-- /toc -->

## Data CSV or translation CSV

The editor picks the importer from the header row. A table whose header has no language code (`name,class,hp,ranged`) is imported with **CSV Dataset**: the file ships unchanged in the PCK and loads as `CSV`. A header with a language column (`keys,en,de,fr`) is imported with **CSV Translation** and loads as a `Translation`. You don't have to do anything for either case.

If the guess is wrong, select the file in the FileSystem dock, pick the other importer in the Import dock and click **Reimport**. **Keep File (exported as is)** works for data tables too, but the FileSystem dock then shows the file without the `CSV` type. In a translation table, an invalid header cell is one error per file and an unknown language code one warning per file; prefix a column with `_` (`_notes`) to have it ignored.

## In the editor

Double-click `resources/units.csv`: it opens in the script editor, and the **CSV Table** dock shows the same file at the bottom. In the text, columns cycle through six colors and delimiters have the symbol color. `units_schema.tres` is listed for this file, so the editor also checks the cells: the `ghost` row has an unknown class, too much `hp` and `maybe` for a `bool`, and the status line shows the first of the three issues.

![units.csv in the script editor: four units, the ghost row marked, status line "3 issues. Line 5: class: unknown is not one of: warrior,ranger,caster."](images/CSV/text-csv-units.png)

The **CSV Table** dock shows the same data as a table. With the schema, `class` is an option list, `ranged` a check box, and cells the schema rejects are red with the message as tooltip. A value that is no option or no `bool`, such as `unknown` and `maybe` in the `ghost` row, stays a text cell, so one click doesn't overwrite it.

![CSV Table dock of units.csv: columns name, class, hp, ranged; the ghost row shows unknown, 500 and maybe in red text cells](images/CSV/csv-table-dock.png)

Both editors stay in sync, and every table edit is one undo step:

| In the dock | Does |
|---|---|
| Double-click a cell | Edits it; Enter or a click elsewhere commits. |
| **Add Row**, **Insert Row**, **Remove Rows** | Change the rows (insert goes before the selected row). |
| **Ctrl+C**, **Ctrl+V** | Copy and paste tab-separated blocks, the format of spreadsheets; a paste past the last row appends rows, a paste wider than the table is cut at the last column. |
| **Schema** | Picks another schema for this session (not saved). |
| **Previous**, **Next** | Pages of 500 rows, so files with 100 000 rows stay fast. |
| **Save** | Saves the file. |

Text that does not parse makes the table read-only until it parses again.

Select the file once instead of double-clicking, and the Inspector shows a compact view of it: the summary `CSV: 4 rows, 4 columns`, the schema result `Parsed. Schema units_schema.tres: 3 issues.` with the three issues below (double-click one to open its line), and the first 100 rows as a read-only table with row numbers and the header as column titles. A bigger file ends with a line such as `19900 more rows`. **Validate** checks the schema again. The Inspector has no dock buttons: double-click the file and the [Data Tables](Data-Docks) dock opens by itself (data and translation CSVs); **Open as Text** is in the FileSystem context menu. The stored `header` and `data` are hidden in this view; **Raw Properties** shows their editors. More in [Data File Inspector](Data-File-Inspector).

![Inspector of units.csv: summary CSV: 4 rows, 4 columns, three schema issues, the buttons Open as Text, Open in Table and Validate, and a table with the rows knight, archer, mage and ghost](images/CSV/insp-csv.png)

## The data

`CSV` is a [TextDataFormat](Class-TextDataFormat) resource. `data` is an `Array` of rows, each a `PackedStringArray`; the first line is the `header` and not part of `data`. Cells are always `String`s, there is no type guessing (`007` stays `"007"`). Columns are `int` indices; `find_column(name)` resolves a header name. In C#, the class is called `Csv`.

To read typed values, give a [DataTableSchema](Data-Schemas): `get_typed_row()` returns a `Dictionary` with an `int` for `hp` and a `bool` for `ranged`, `get_typed_column()` a packed array, `append_typed_row()` writes typed values back.

## The file

The `units.csv` of this page:

```csv
name,class,hp,ranged
knight,warrior,100,false
archer,ranger,60,true
mage,caster,45,true
ghost,unknown,500,maybe
```

A `.tsv` file is the same table with a tab as delimiter. Cells that contain the delimiter, a double quote, a line break or leading or trailing spaces are written in double quotes, and a quote inside is doubled (`""`). The delimiter is [SerializerOptions](Class-SerializerOptions) `csv_delimiter` (one character: `,`, `;` or a tab), set per file with `options` or for the project in `filesystem/resources/text_formats/csv_delimiter`; `.tsv` files use a tab unless `options` says otherwise. Spreadsheets in many locales save with `;`.

## Using the API

**GDScript**
```gdscript
var units := load("res://csv/resources/units.csv") as CSV
var hp := units.find_column("hp")
for row in units.get_row_count():
	print(units.get_cell(row, 0), ": ", units.get_cell(row, hp).to_int(), " hp")
print(units.get_row_as_dictionary(1)) # Prints { "name": "archer", "class": "ranger", "hp": "60", "ranged": "true" }

var schema := load("res://csv/resources/units_schema.tres") as DataTableSchema
var archer := units.get_typed_row(1, schema)
print(archer["hp"] + 10) # Prints 70: hp is an int now
```

**C#**
```csharp
var units = GD.Load<Csv>("res://csv/resources/units.csv");
int hp = units.FindColumn("hp");
for (int row = 0; row < units.GetRowCount(); row++)
    GD.Print(units.GetCell(row, 0), ": ", units.GetCell(row, hp).ToInt(), " hp");

var schema = GD.Load<DataTableSchema>("res://csv/resources/units_schema.tres");
Godot.Collections.Dictionary archer = units.GetTypedRow(1, schema);
GD.Print((int)archer["hp"] + 10); // Prints 70
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/csv.hpp>
#include <godot_cpp/classes/data_table_schema.hpp>

Ref<CSV> units = ResourceLoader::get_singleton()->load("res://csv/resources/units.csv");
int hp = units->find_column("hp");
for (int row = 0; row < units->get_row_count(); row++) {
	UtilityFunctions::print(units->get_cell(row, 0), ": ", units->get_cell(row, hp).to_int(), " hp");
}

Ref<DataTableSchema> schema = ResourceLoader::get_singleton()->load("res://csv/resources/units_schema.tres");
Dictionary archer = units->get_typed_row(1, schema);
UtilityFunctions::print(int(archer["hp"]) + 10); // Prints 70
```

To change a table, use `set_cell()`, `set_row()`, `append_row()`, `insert_row()`, `remove_row()`, `insert_column()` and `remove_column()` on an instance you loaded from `user://` with `load(path)`, then `save(path)`. `get_cells()` and `set_cells()` read and write blocks of cells; with a tab delimiter and no header, `CSV.stringify()` and `CSV.parse_string()` turn a block into spreadsheet text and back, as the dock's copy and paste does. A row wider than the header is saved with empty header names for the extra columns, so the file still parses.

For text you already have, `CSV.parse_string(text)` returns an `Array` of `Dictionary` keyed by column name (an `Array` of `PackedStringArray` with `csv_headers = false`), and `CSV.stringify(rows)` writes rows back. `parse()` on an instance returns an error code; for `a,b\n1,"open` the message is `Line 2: the quoted cell is not closed.`

## Add and remove columns

`insert_column(column, name, value)` adds a column at an index from `0` to `get_column_count()`: `name` goes into the header, `value` into every row. `remove_column(column)` takes a column out of the header and every row. Both change the table in one step and emit `changed` once, so an editor tool can wrap each call in one undo action. Like every edit, they drop the kept text: comments and formatting of the file are lost on the next save.

A new, empty `CSV` gets its header from the names, so a table can be built in code without writing the header row by hand.

**GDScript**
```gdscript
var roster := CSV.new()
roster.parse("name,hp\narcher,60\nknight,120\n")
roster.insert_column(1, "class", "melee")
roster.set_cell(0, 1, "ranger")
print(roster.encode_to_text()) # Prints "name,class,hp\narcher,ranger,60\nknight,melee,120\n"
roster.remove_column(roster.find_column("hp"))
print(roster.header) # Prints ["name", "class"]

var table := CSV.new()
table.insert_column(0, "id")
table.insert_column(1, "name")
table.append_row(PackedStringArray(["1", "Ann"]))
table.save("user://players.csv")
```

**C#**
```csharp
var roster = new Csv();
roster.Parse("name,hp\narcher,60\nknight,120\n");
roster.InsertColumn(1, "class", "melee");
roster.SetCell(0, 1, "ranger");
GD.Print(roster.EncodeToText()); // Prints "name,class,hp\narcher,ranger,60\nknight,melee,120\n"
roster.RemoveColumn(roster.FindColumn("hp"));
GD.Print(string.Join(", ", roster.Header)); // Prints "name, class"

var table = new Csv();
table.InsertColumn(0, "id");
table.InsertColumn(1, "name");
table.AppendRow(new[] { "1", "Ann" });
table.Save("user://players.csv");
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/csv.hpp>

Ref<CSV> roster;
roster.instantiate();
roster->parse("name,hp\narcher,60\nknight,120\n");
roster->insert_column(1, "class", "melee");
roster->set_cell(0, 1, "ranger");
UtilityFunctions::print(roster->encode_to_text()); // Prints "name,class,hp\narcher,ranger,60\nknight,melee,120\n"
roster->remove_column(roster->find_column("hp"));
UtilityFunctions::print(roster->get_header()); // Prints ["name", "class"]
```

An index out of range prints an error and changes nothing. Without a header (`SerializerOptions.csv_headers = false`) and without a name, only the rows change. A row shorter than the new column's index gets the value only if it is not empty; missing cells read as empty anyway.

See [`CSV`](Class-CSV#insert_column) for the reference.

## Large files

`CSV` keeps every cell in memory. For files with hundreds of thousands of rows, `CSVReader` reads one row at a time from the file: memory is one row and a 64 KiB buffer. It follows the same CSV rules as `CSV` (quoted cells with delimiters, quotes and line breaks, blank lines skipped, byte order mark ignored) and takes the delimiter and header setting from `SerializerOptions`. It reads through `FileAccess`, so `res://`, `user://` and packed files work on every platform, including the Web export.

`CSVReader` is a [`RecordReader`](Record-Readers-And-Writers) like the readers of the other text formats. As in `DataTable.load()`, an empty unquoted cell is absent from `read_record()` (`""` is an empty text), a row with more cells than the header adds `column_N` columns, and empty or repeated header names become `column_N` and `name_2`. `is_eof()` is `true` right after the last row. `CSVWriter` writes the same files.

Read rows in order, or jump to a row for paging. The reader remembers the file position of every 1024th row it passes, so `seek_record()` back, or forward within 1024 rows, is cheap; a first jump far ahead reads every row on the way (without building cells). `count_records()` reads the file once.

An invalid row (an unclosed quote) stops the reader: `get_error()`, `get_error_message()` and `get_error_line()` tell what and where, the read methods return empty results, and `seek_record()` clears the error.

**GDScript**
```gdscript
var reader = CSVReader.open("user://big.csv")
print(reader.get_header()) # ["name", "level"]
while true:
	var row = reader.read_row()
	if row.is_empty():
		break # The end of the file, or an error: see reader.get_error().
	print(row[0])

# One page of 50 rows, starting at row 100000.
reader.seek_record(100000)
var page = reader.read_rows(50)
print(reader.count_records())

# A row as a Dictionary keyed by the header.
reader.seek_record(0)
var record = reader.read_record() # { "name": "Ann", "level": "3" }
```

**C#**
```csharp
var reader = CsvReader.Open("user://big.csv");
GD.Print(reader.GetHeader()); // ["name", "level"]
while (true)
{
    var row = reader.ReadRow();
    if (row.Length == 0)
    {
        break; // The end of the file, or an error: see reader.GetError().
    }
    GD.Print(row[0]);
}

// One page of 50 rows, starting at row 100000.
reader.SeekRecord(100000);
var page = reader.ReadRows(50);
GD.Print(reader.CountRecords());

// A row as a Dictionary keyed by the header.
reader.SeekRecord(0);
var record = reader.ReadRecord(); // { "name": "Ann", "level": "3" }
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/csv_reader.hpp>

Ref<CSVReader> reader = CSVReader::open("user://big.csv");
for (;;) {
    PackedStringArray row = reader->read_row();
    if (row.is_empty()) {
        break; // The end of the file, or an error: see reader->get_error().
    }
    UtilityFunctions::print(row[0]);
}

reader->seek_record(100000);
Array page = reader->read_rows(50);
```

Class reference: [CSVReader](Class-CSVReader). Numbers: [Measurements](#measurements).

## A unit roster with checked data

The game builds its unit list from the table at start and refuses rows that fail the schema, so a typo in the spreadsheet never reaches a battle.

**GDScript**
```gdscript
extends Node

var units: Array[Dictionary] = []

func _ready() -> void:
	var table := load("res://csv/resources/units.csv") as CSV
	var schema := load("res://csv/resources/units_schema.tres") as DataTableSchema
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
        var table = GD.Load<Csv>("res://csv/resources/units.csv");
        var schema = GD.Load<DataTableSchema>("res://csv/resources/units_schema.tres");
        DataTableValidation check = table.Validate(schema);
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
	Ref<CSV> table = ResourceLoader::get_singleton()->load("res://csv/resources/units.csv");
	Ref<DataTableSchema> schema = ResourceLoader::get_singleton()->load("res://csv/resources/units_schema.tres");
	Ref<DataTableValidation> check = table->validate(schema);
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

A CSV with a language column (`resources/ui.csv`: `keys,en,de,fr,_notes`) opens in the dock too, in translation mode. It marks the empty locale cells of a message row (missing translations), invalid and unknown locale columns, repeated `?context` or `?plural` columns and a key used twice in the same context. The status line counts the missing translations per locale; for `ui.csv` it starts with `Missing translations: en: 0, de: 1, fr: 2.` Columns starting with `_` are ignored, as in the importer. Such a file has no shared resource: while the script editor has unsaved text of the same file, the table refuses edits with "The text editor has unsaved changes of this file. Save or discard them before editing the table." Save the text first.

The same check runs in code with `validate_translation()`, for example in a build step:

**GDScript**
```gdscript
var ui := CSV.new()
ui.load("res://csv/resources/ui.csv")
var check := ui.validate_translation()
for i in check.get_issue_count():
	if check.get_issue_kind(i) == DataTableValidation.ISSUE_KIND_EMPTY_REQUIRED:
		print("Missing ", check.get_issue_field(i), " in row ", check.get_issue_row(i))
```

**C#**
```csharp
var ui = new Csv();
ui.Load("res://csv/resources/ui.csv");
DataTableValidation check = ui.ValidateTranslation();
for (int i = 0; i < check.GetIssueCount(); i++)
{
    if (check.GetIssueKind(i) == DataTableValidation.IssueKind.EmptyRequired)
        GD.Print("Missing ", check.GetIssueField(i), " in row ", check.GetIssueRow(i));
}
```

**C++ (GDExtension)**
```cpp
Ref<CSV> ui;
ui.instantiate();
ui->load("res://csv/resources/ui.csv");
Ref<DataTableValidation> check = ui->validate_translation();
for (int i = 0; i < check->get_issue_count(); i++) {
	if (check->get_issue_kind(i) == DataTableValidation::ISSUE_KIND_EMPTY_REQUIRED) {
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
- Class reference: [CSV](Class-CSV), [CSVReader](Class-CSVReader), [TextDataFormat](Class-TextDataFormat), [SerializerOptions](Class-SerializerOptions), [DataTableSchema](Class-DataTableSchema), [DataTableValidation](Class-DataTableValidation).
- Test project: [`csv`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/csv)

## Measurements
Measured on AMD Ryzen 9 9900X (24 threads), Windows, debug editor build, 1,000,000 rows × 5 columns (49.1 MB). Before = `CSV.load()` (the only way today), after = `CSVReader`. Script: `measure.gd`.

| Case | Before (`CSV.load`) | After (`CSVReader`) |
|---|---|---|
| Read all rows once, time | 2029 ms | 830 ms |
| Memory | +446.3 MB | +0.1 MB (peak) |
| `skip_records()` to the end | - | 258 ms |
| `count_records()`, first call | - | 243 ms |
| `seek_record(middle)` + 50 rows, indexed | - | 0.16 ms |
| `seek_record(10)` + 50 rows | - | 0.08 ms |
| `seek_record(middle)`, first jump | - | 120 ms |

The reader is 2.4× faster than loading the whole file and needs almost no memory.

Issues: #5, #73, #268, #277, #278, #279, #280, #281, #392, #393, #421, #439
