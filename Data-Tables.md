# Data tables

Keep rows of game data in one typed table: the units of a strategy game, the items of a shop, the rows of a CSV file or the records of a JSON array. A `DataTable` has columns with a type (`int`, `float`, `String`, `bool`, any other type, or any `Variant`), converts the values you put in, and tells you when something changed. Rows do not need every cell: a cell that a row does not have is **absent**, not `null`, so optional keys of a JSON record survive a round trip.

To show a table on screen with sorting, selection and cell editing, use the [Data Grid](Data-Grid).

The columns of a table are the fields of a [DataSchema](Class-DataSchema), the same resource that [validates data files](Data-Schemas). So a table gets ranges, enums, required and unique fields for free, and two tables can share their columns.

The snippets below are in the test-project folder [`data-tables`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/data-tables), whose `scenes/example_gd.tscn` and `scenes/example_cs.tscn` run them in order.

<!-- toc -->
**Contents**

1\. [Create a table](#create-a-table)<br>
2\. [Cells and absent cells](#cells-and-absent-cells)<br>
3\. [Read a whole column](#read-a-whole-column)<br>
4\. [React to changes](#react-to-changes)<br>
5\. [Find, sort and validate](#find-sort-and-validate)<br>
6\. [Records, JSON and CSV](#records-json-and-csv)<br>
7\. [Share columns with a schema](#share-columns-with-a-schema)<br>
8\. [Your own storage](#your-own-storage)<br>
9\. [Platforms](#platforms)<br>
10\. [Further](#further)<br>
11\. [Measurements](#measurements)
<!-- /toc -->

## Create a table

Add the columns, then the rows. A row is a `Dictionary` of column names and values.

**GDScript**
```gdscript
var units := DataTable.new()
units.add_column(&"id", TYPE_INT)
units.add_column(&"name", TYPE_STRING)
units.add_column(&"hp", TYPE_INT)
units.add_row({ "id": 1, "name": "Archer", "hp": 40 })
units.add_row({ "id": 2, "name": "Knight" })
units.add_row({ "id": 3, "name": "Mage", "hp": 30 })
print("Rows: ", units.get_row_count())
```

**C#**
```csharp
var units = new DataTable();
units.AddColumn("id", Variant.Type.Int);
units.AddColumn("name", Variant.Type.String);
units.AddColumn("hp", Variant.Type.Int);
units.AddRow(new Dictionary { { "id", 1 }, { "name", "Archer" }, { "hp", 40 } });
units.AddRow(new Dictionary { { "id", 2 }, { "name", "Knight" } });
units.AddRow(new Dictionary { { "id", 3 }, { "name", "Mage" }, { "hp", 30 } });
GD.Print("Rows: ", units.GetRowCount());
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/data_table.hpp>

Ref<DataTable> units;
units.instantiate();
units->add_column("id", Variant::INT);
units->add_column("name", Variant::STRING);
units->add_column("hp", Variant::INT);
Dictionary archer;
archer["id"] = 1;
archer["name"] = "Archer";
archer["hp"] = 40;
units->add_row(archer);
```

A column without a type (`add_column(&"notes")`) holds any `Variant`. `add_column()` takes a position as third argument; `remove_column()`, `rename_column()` and `insert_row()`, `remove_rows()`, `set_row()` change the shape later.

## Cells and absent cells

Values are converted to the column type: the text `"55"` and the float `55.0` both become the `int` `55`. A value that does not convert prints an error and changes nothing.

**GDScript**
```gdscript
var hp_column: int = units.find_column(&"hp")
units.set_cell(1, hp_column, "55")
var knight_hp: int = units.get_cell(1, hp_column)

units.erase_cell(1, hp_column)
var has_hp: bool = units.has_cell(1, hp_column)  # false
var knight: Dictionary = units.get_row(1)         # { "id": 2, "name": "Knight" }
```

**C#**
```csharp
int hpColumn = units.FindColumn("hp");
units.SetCell(1, hpColumn, "55");
int knightHp = units.GetCell(1, hpColumn).AsInt32();

units.EraseCell(1, hpColumn);
bool hasHp = units.HasCell(1, hpColumn);  // false
Dictionary knight = units.GetRow(1);      // { "id": 2, "name": "Knight" }
```

An absent cell returns `null` from `get_cell()`. In a column without a type, `null` is a value of its own: use `has_cell()` to tell the two apart.

## Read a whole column

The cells are stored per column. `get_column()` returns the column as one array: a `PackedInt64Array` for `int`, `PackedFloat64Array` for `float`, `PackedStringArray` for `String`, `PackedByteArray` (0 and 1) for `bool`, an `Array` for every other column. Absent cells hold `0`, `""` or `null` there.

**GDScript**
```gdscript
var hp_values: PackedInt64Array = units.get_column(hp_column)
print("All hp: ", hp_values)
```

**C#**
```csharp
long[] hpValues = units.GetColumn(hpColumn).AsInt64Array();
GD.Print("All hp: ", string.Join(", ", hpValues));
```

A packed column is shared with the table until the column changes next (that change copies it once while you hold the array); an `Array` column is always a copy. This is the fast path for game code that reads many values per frame.

## React to changes

Every change emits one specific signal and then `changed`. A view connects to the specific ones and updates only what changed, without polling.

| Signal | When |
|---|---|
| `cells_changed(row, column, row_count, column_count)` | cells were set, erased or reordered (a block of rows and columns) |
| `rows_inserted(row, count)` | rows were added or inserted |
| `rows_removed(row, count)` | rows were removed |
| `columns_changed()` | a column was added, removed, renamed or retyped, or the schema changed |

**GDScript**
```gdscript
units.cells_changed.connect(_on_cells_changed)
units.rows_inserted.connect(_on_rows_inserted)
units.set_cell(0, hp_column, 45)
units.add_row({ "id": 4, "name": "Rogue", "hp": 35 })
```

**C#**
```csharp
units.CellsChanged += OnCellsChanged;
units.RowsInserted += OnRowsInserted;
units.SetCell(0, hpColumn, 45);
units.AddRow(new Dictionary { { "id", 4 }, { "name", "Rogue" }, { "hp", 35 } });
```

## Find, sort and validate

`find_rows()` returns the rows whose cell equals a value. `sort_rows()` sorts the data itself; the sort is stable and absent cells come last. `validate()` checks the rows against the rules of the columns ([Data schemas](Data-Schemas)).

**GDScript**
```gdscript
var strong: PackedInt32Array = units.find_rows(hp_column, 45)
units.sort_rows(hp_column, DataTable.SORT_ORDER_DESCENDING)

var hp_field: DataField = units.schema.get_field(&"hp")
hp_field.required = true
var validation: DataValidation = units.validate()
print("Issues: ", validation.get_issue_count())
```

**C#**
```csharp
int[] strong = units.FindRows(hpColumn, 45);
units.SortRows(hpColumn, DataTable.SortOrder.Descending);

DataField hpField = units.Schema.GetField("hp");
hpField.Required = true;
DataValidation validation = units.Validate();
GD.Print("Issues: ", validation.GetIssueCount());
```

`set_column_type()` changes the type of a column and returns a `DataValidation` with the cells that did not convert; those cells are absent afterwards.

## Records, JSON and CSV

`create_from_records()` builds a table from an `Array` of `Dictionary` records (parsed JSON, YAML or TOML). The columns are the keys of all records in first-seen order; a column gets the type its values share, otherwise (also for `int` and `float` together) it holds any `Variant`, so every value keeps its type. Keys that are not Strings become String column names. `to_records()` gives the records back, without the keys a record did not have.

**GDScript**
```gdscript
var records: Array = JSON.parse_string('[{"id": 1, "tags": ["fast"]}, {"id": 2}]')
var from_json := DataTable.create_from_records(records)
print("Back to JSON: ", JSON.stringify(from_json.to_records()))
```

**C#**
```csharp
Array records = Json.ParseString("[{\"id\": 1, \"tags\": [\"fast\"]}, {\"id\": 2}]").AsGodotArray();
DataTable fromJson = DataTable.CreateFromRecords(records);
GD.Print("Back to JSON: ", Json.Stringify(fromJson.ToRecords()));
```

`create_from_csv()` reads a [CSV](CSV) resource: the header names the columns, a schema gives them types and rules (by header name), other columns are `String`. An empty cell of a typed column is absent. `to_csv()` writes the table back.

**GDScript**
```gdscript
var csv: CSV = units.to_csv()
var from_csv := DataTable.create_from_csv(csv, units.schema)
```

**C#**
```csharp
Csv csv = units.ToCsv();
DataTable fromCsv = DataTable.CreateFromCsv(csv, units.Schema);
```

## Share columns with a schema

A new table has no `schema` (`null`); the first `add_column()` creates the table's own one, which `duplicate()` copies with the table. Assign a saved `DataSchema` (`.tres`) to give several tables the same columns: a column added to one table appears in all of them, and a field you add or remove in the schema adds or removes the column. Cells follow their field, or a field of the same name when you assign another schema.

**GDScript**
```gdscript
var shared := DataSchema.create_from_dictionary({ "id": TYPE_INT, "name": TYPE_STRING })
var heroes := DataTable.new()
heroes.schema = shared
var villains := DataTable.new()
villains.schema = shared
heroes.add_column(&"level", TYPE_INT)
print("Villain columns: ", villains.get_column_count())  # 3
```

**C#**
```csharp
DataSchema shared = DataSchema.CreateFromDictionary(new Dictionary { { "id", (int)Variant.Type.Int }, { "name", (int)Variant.Type.String } });
var heroes = new DataTable();
heroes.Schema = shared;
var villains = new DataTable();
villains.Schema = shared;
heroes.AddColumn("level", Variant.Type.Int);
GD.Print("Villain columns: ", villains.GetColumnCount());  // 3
```

A table saved as `.tres` stores its cells per column, with the absent rows of each column.

## Your own storage

The cells of a table can live somewhere else, for example in a file you read on demand or in a database. Extend `DataTable` and override its storage methods; the columns still come from the schema. Override all of them.

| Method | Does |
|---|---|
| `_get_row_count()` | the number of rows |
| `_has_cell(row, column)`, `_get_cell(row, column)` | read a cell |
| `_set_cell(row, column, value)`, `_erase_cell(row, column)` | write a cell (the value has the column type) |
| `_insert_rows(row, count)`, `_remove_rows(row, count)` | rows; inserted cells are absent |
| `_insert_column(column)`, `_remove_column(column)` | columns; the field is already (still) in the schema |

**GDScript**
```gdscript
class RowsTable extends DataTable:
	var cells: Array[Dictionary] = []

	func _get_row_count() -> int:
		return cells.size()

	func _get_cell(row: int, column: int) -> Variant:
		return cells[row][column]

	func _has_cell(row: int, column: int) -> bool:
		return cells[row].has(column)

	func _set_cell(row: int, column: int, value: Variant) -> void:
		cells[row][column] = value

	func _erase_cell(row: int, column: int) -> void:
		cells[row].erase(column)

	func _insert_rows(row: int, count: int) -> void:
		for index in count:
			cells.insert(row, {})

	func _remove_rows(row: int, count: int) -> void:
		for index in count:
			cells.remove_at(row)
```

**C#**
```csharp
public partial class RowsTable : DataTable
{
    public Array<Dictionary> Cells { get; } = [];

    public override int _GetRowCount() => Cells.Count;
    public override Variant _GetCell(int row, int column) => Cells[row][column];
    public override bool _HasCell(int row, int column) => Cells[row].ContainsKey(column);
    public override void _SetCell(int row, int column, Variant value) => Cells[row][column] = value;
    public override void _EraseCell(int row, int column) => Cells[row].Remove(column);
    // _InsertRows, _RemoveRows, _InsertColumn, _RemoveColumn as in the test project.
}
```

**C++ (GDExtension)**
```cpp
class RowsTable : public DataTable {
	GDCLASS(RowsTable, DataTable);
	TypedArray<Dictionary> cells;

protected:
	static void _bind_methods() {}

public:
	int _get_row_count() const override { return cells.size(); }
	Variant _get_cell(int p_row, int p_column) const override { return Dictionary(cells[p_row])[p_column]; }
	bool _has_cell(int p_row, int p_column) const override { return Dictionary(cells[p_row]).has(p_column); }
	// _set_cell, _erase_cell, _insert_rows, _remove_rows, _insert_column, _remove_column likewise.
};
```

`sort_rows()`, `find_rows()`, `get_column()`, the conversions and the signals work on top of these methods. `sort_rows()` rewrites the cells in place with `_set_cell()` and `_erase_cell()`; it does not remove and insert rows.

## Platforms

`DataTable` is plain core code without threads or files: it works on Windows, Linux, macOS, Android, iOS and in the Web export.

## Further

- [DataTable](Class-DataTable) class reference
- [Data schemas](Data-Schemas): the rules of the columns
- [CSV](CSV): the CSV resource

## Measurements

Windows, release editor build with tests, one run.

| Operation | Data | Time |
|---|---|---|
| Append rows (`add_row()`, 3 cells set per row) | 100k rows × 10 columns | 118.6 ms |
| `create_from_records()` | 100k × 3 | 109.3 ms |
| `create_from_csv()` | 100k × 3 | 48.1 ms |
| `sort_rows()` by an `int` column | 100k rows | 58.5 ms |
| `get_column()` | 100k rows | < 0.1 ms |
| Save `.tres` | 100k × 3 | 112.2 ms |
| Load `.tres` | 100k × 3 | 122.7 ms |
