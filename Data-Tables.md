# Data tables

Keep rows of game data in one typed table: the units of a strategy game, the items of a shop, the rows of a CSV file or the records of a JSON array. A `DataTable` has columns with a type (`int`, `float`, `String`, `bool`, any other type, or any `Variant`), converts the values you put in, and tells you when something changed. Rows do not need every cell: a cell that a row does not have is **absent**, not `null`, so optional keys of a JSON record survive a round trip.

To show a table on screen with sorting, selection and cell editing, use the [Data Grid](Data-Table-Grid).

The columns of a table come from a [DataTableSchema](Class-DataTableSchema), the same resource that [validates data files](Data-Schemas). So a table gets ranges, enums, required and unique columns for free, and two tables can share their columns.

The snippets below are in the test-project folder [`data-tables`](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/data-tables), whose `scenes/example_gd.tscn` and `scenes/example_cs.tscn` run them in order.

<!-- toc -->
**Contents**

1\. [Create a table](#create-a-table)<br>
2\. [Name the table and its rows](#name-the-table-and-its-rows)<br>
3\. [Many columns and rows at once](#many-columns-and-rows-at-once)<br>
4\. [Cells and absent cells](#cells-and-absent-cells)<br>
5\. [Read a whole column](#read-a-whole-column)<br>
&emsp;5.1\. [Memory of text columns](#memory-of-text-columns)<br>
6\. [React to changes](#react-to-changes)<br>
7\. [Find, sort and validate](#find-sort-and-validate)<br>
8\. [Find a row by its key](#find-a-row-by-its-key)<br>
9\. [Records, JSON and CSV](#records-json-and-csv)<br>
10\. [Share columns with a schema](#share-columns-with-a-schema)<br>
11\. [Columns from a class](#columns-from-a-class)<br>
12\. [Your own storage](#your-own-storage)<br>
13\. [Grid: header editing, filter, drops and enums](#grid-header-editing-filter-drops-and-enums)<br>
14\. [Container: toolbar, search, status bar and undo](#container-toolbar-search-status-bar-and-undo)<br>
15\. [Platforms](#platforms)<br>
16\. [Further](#further)<br>
17\. [Measurements](#measurements)<br>
&emsp;17.1\. [Text columns (#530)](#text-columns-530)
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

## Name the table and its rows

- `table_name` names the table, `row_name` one row.
- Formats that name their parts use them: a YAML or TOML key, an XML root and row element, a database table.
- Empty (default): the format's own name.

**GDScript**
```gdscript
units.table_name = &"Units"
units.row_name = &"Unit"
```

**C#**
```csharp
units.TableName = "Units";
units.RowName = "Unit";
```

## Many columns and rows at once

- `add_columns()` takes a `Dictionary` of name and type. It adds all columns or none: one bad name or type adds nothing.
- `add_rows()` appends many rows and sends one `rows_inserted`.
- `insert_rows()` does the same at a position.
- `rows` is every row as a `Dictionary`. Setting it replaces all rows.

**GDScript**
```gdscript
var items := DataTable.new()
items.add_columns({ "id": TYPE_INT, "name": TYPE_STRING, "price": TYPE_FLOAT })
items.add_rows([{ "id": 1, "name": "Potion", "price": 5.0 }, { "id": 2, "name": "Ether" }])
items.insert_rows(1, [{ "id": 3, "name": "Elixir", "price": 40.0 }])
print(items.get_column_types())  # { "id": 2, "name": 4, "price": 3 }
print(items.rows)
```

**C#**
```csharp
var items = new DataTable();
items.AddColumns(new Dictionary { { "id", (int)Variant.Type.Int }, { "name", (int)Variant.Type.String }, { "price", (int)Variant.Type.Float } });
items.AddRows(new Dictionary[] { new Dictionary { { "id", 1 }, { "name", "Potion" }, { "price", 5.0 } }, new Dictionary { { "id", 2 }, { "name", "Ether" } } });
items.InsertRows(1, new Dictionary[] { new Dictionary { { "id", 3 }, { "name", "Elixir" }, { "price", 40.0 } } });
GD.Print(items.GetColumnTypes());
GD.Print(items.Rows);
```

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

The cells are stored per column. `get_column_values()` returns the column as one array: a `PackedInt64Array` for `int`, `PackedFloat64Array` for `float`, `PackedStringArray` for `String`, `PackedByteArray` (0 and 1) for `bool`, an `Array` for every other column (also `StringName`). Absent cells hold `0`, `""` or `null` there.

**GDScript**
```gdscript
var hp_values: PackedInt64Array = units.get_column_values(hp_column)
print("All hp: ", hp_values)
```

**C#**
```csharp
long[] hpValues = units.GetColumnValues(hpColumn).AsInt64Array();
GD.Print("All hp: ", string.Join(", ", hpValues));
```

A packed column is shared with the table until the column changes next (that change copies it once while you hold the array); an `Array` column is always a copy. This is the fast path for game code that reads many values per frame.

A text column is decoded into a new array on every call, so read it once and keep the result.

### Memory of text columns

- `String` and `StringName` columns store one block of UTF-8 text per column plus a 4-byte offset per row, like the columns of a `LocalizationCatalog`.
- A 40-character Latin cell costs about 44 bytes instead of about 180 bytes as its own `String`.
- `get_cell()` on a text column decodes a new `String`; on a `StringName` column it also interns the name.
- Changing a text writes it at the end of the block. The column cleans up once more than half of the block is unused, and after loading or adding many rows at once.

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

var hp_field: DataTableColumn = units.schema.get_column(&"hp")
hp_field.required = true
var validation: DataTableValidation = units.validate()
print("Issues: ", validation.get_issue_count())
```

**C#**
```csharp
int[] strong = units.FindRows(hpColumn, 45);
units.SortRows(hpColumn, DataTable.SortOrder.Descending);

DataTableColumn hpField = units.Schema.GetColumn("hp");
hpField.Required = true;
DataTableValidation validation = units.Validate();
GD.Print("Issues: ", validation.GetIssueCount());
```

`set_column_type()` changes the type of a column and returns a `DataTableValidation` with the cells that did not convert; those cells are absent afterwards.

## Find a row by its key

- Set `key_column` on the schema to the column that identifies a row, such as `id`.
- `find_row(key)` returns the first row with that key, or `-1`.
- The first call builds an index of the keys. Every change of rows, cells or columns drops it, so lookups between changes are fast.
- `key_column` does not make the key unique. Set `unique` on the column, and `validate()` reports repeated keys.

**GDScript**
```gdscript
units.schema.key_column = &"id"
units.schema.get_column(&"id").unique = true
var knight_row: int = units.find_row(2)  # 1
```

**C#**
```csharp
units.Schema.KeyColumn = "id";
units.Schema.GetColumn("id").Unique = true;
int knightRow = units.FindRow(2);  // 1
```

## Records, JSON and CSV

`create_from_records()` builds a table from an `Array` of `Dictionary` records (parsed JSON, YAML or TOML). The columns are the keys of all records in first-seen order; a column gets the type its values share, otherwise (also for `int` and `float` together) it holds any `Variant`, so every value keeps its type. Keys that are not Strings become String column names. `rows` gives the records back, without the keys a record did not have.

**GDScript**
```gdscript
var records: Array = JSON.parse_string('[{"id": 1, "tags": ["fast"]}, {"id": 2}]')
var from_json := DataTable.create_from_records(records)
print("Back to JSON: ", JSON.stringify(from_json.rows))
```

**C#**
```csharp
Array records = Json.ParseString("[{\"id\": 1, \"tags\": [\"fast\"]}, {\"id\": 2}]").AsGodotArray();
DataTable fromJson = DataTable.CreateFromRecords(records);
GD.Print("Back to JSON: ", Json.Stringify(fromJson.Rows));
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

A new table has no `schema` (`null`); the first `add_column()` creates the table's own one, which `duplicate()` copies with the table. Assign a saved `DataTableSchema` (`.tres`) to give several tables the same columns:

- A column added to one table appears in all of them.
- A column you add or remove in the schema adds or removes it in the table.
- Cells follow their column, or a column of the same name when you assign another schema.

**GDScript**
```gdscript
var shared := DataTableSchema.create_from_dictionary({ "id": TYPE_INT, "name": TYPE_STRING })
var heroes := DataTable.new()
heroes.schema = shared
var villains := DataTable.new()
villains.schema = shared
heroes.add_column(&"level", TYPE_INT)
print("Villain columns: ", villains.get_column_count())  # 3
```

**C#**
```csharp
DataTableSchema shared = DataTableSchema.CreateFromDictionary(new Dictionary { { "id", (int)Variant.Type.Int }, { "name", (int)Variant.Type.String } });
var heroes = new DataTable();
heroes.Schema = shared;
var villains = new DataTable();
villains.Schema = shared;
heroes.AddColumn("level", Variant.Type.Int);
GD.Print("Villain columns: ", villains.GetColumnCount());  // 3
```

A table saved as `.tres` stores its cells per column, with the absent rows of each column.

## Columns from a class

- `DataTableSchema.create_from_class()` makes one column per stored property of a class, without an instance.
- Pass the class name, a `Script` or a typed `Array` of the class. An empty typed array works too.
- Base class properties come first.
- Skipped: `Resource` properties, `script` and `metadata/*`, and types that are not data types.
- An enum stays an `int` column with its enum hint. A resource property becomes a `String` path.

**GDScript**
```gdscript
# item.gd
class_name Item
extends Resource

@export var id: int
@export var item_name: String
@export var price: float
```

```gdscript
var items := DataTable.new()
items.schema = DataTableSchema.create_from_class(Item)  # or &"Item"
```

**C#**
```csharp
[GlobalClass]
public partial class Item : Resource
{
    [Export] public int Id { get; set; }
    [Export] public string ItemName { get; set; }
    [Export] public float Price { get; set; }
}
```

```csharp
var items = new DataTable { Schema = DataTableSchema.CreateFromClass("Item") };
```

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

`sort_rows()`, `find_rows()`, `get_column_values()`, the conversions and the signals work on top of these methods. `sort_rows()` rewrites the cells in place with `_set_cell()` and `_erase_cell()`; it does not remove and insert rows.

## Grid: header editing, filter, drops and enums

The grid is a [DataTableGrid](Class-DataTableGrid) control; the end of the example and test scripts of the folder use it.

- **Header editing:** `column_edit` is a bit set of `COLUMN_EDIT_RENAME` (double click on a title or Shift + F2), `COLUMN_EDIT_RETYPE` (click on the type), `COLUMN_EDIT_STRUCTURE` (insert and remove columns) and `COLUMN_EDIT_RESIZE` (the default). In code, `apply_column_edit(column, COLUMN_ACTION_RENAME, "title")` does the same; `column_edit_requested` reports every edit, and with `commit_edits` the grid changes the table.
- **Filter:** `filter_text` and `filter_column` (or `set_filter()`) show only the matching rows; `get_shown_row_count()` counts them. The table keeps all rows, and `get_view_row()` returns `-1` for a hidden row.
- **Drag and drop:** dropping data on an editable cell writes a value. The default takes a resource path that fits the column. For a node path or the text of a node, override `_get_drop_value(row, column, data)` and return the value, or `null` to refuse the drop.
- **Enum cells:** `set_enum_values()` on the column makes the cell editor an `OptionButton` with the names:

```gdscript
var rank := table.schema.get_column(&"rank")
rank.set_enum_values(["bronze", "silver", "gold"])
```

- **Read-only lists:** `select_mode = SELECT_MODE_NONE` selects nothing; clicks are still reported by `cell_clicked`.

## Container: toolbar, search, status bar and undo

[DataTableContainer](Class-DataTableContainer) puts a toolbar, a search field, the grid and a status bar around the grid, and shows a text while the table has no rows. Use `get_grid()`, `get_toolbar()` and `get_status_bar()` to reach the parts.

- **Toolbar:** `toolbar_buttons` is a bit set of `TOOLBAR_ADD_ROW`, `TOOLBAR_REMOVE_ROWS` (the default), `TOOLBAR_UNDO` and `TOOLBAR_REDO`; `toolbar_visible` hides the toolbar. Your own buttons go into `get_toolbar()` and come after the built-in ones.
- **Search and status:** `search_visible` shows the search field (Ctrl + F), which filters all columns. `status_bar_visible` shows "12 / 340 rows, 2 selected"; `set_status_message("Saved")` adds a message on the right, an empty text clears it.
- **Ctrl + G:** asks for a row number in the status bar and selects that row.
- **Empty text:** `set_empty_text("No units")` is shown over the grid while the table has no rows; an empty text restores "No rows".
- **Undo:** `undo_redo` takes an `UndoRedo` history. Every cell, paste, row and column edit of the grid becomes one undo step (Ctrl + Z, Ctrl + Shift + Z or Ctrl + Y). Without a history the container only emits `undo_requested` and `redo_requested`, and the owner answers them. The container does not own the history: set `undo_redo` to `null`, then free it. A removed column gets its `DataTableColumn` settings back on undo; a new `table` clears the history.
- **Editing:** the container writes the edits to the table; use `table` on the container, not `get_grid().table`, so the status stays in sync.

```gdscript
var box := DataTableContainer.new()
box.table = units
var history := UndoRedo.new() # The box does not own it.
box.undo_redo = history
box.toolbar_buttons = DataTableContainer.TOOLBAR_ADD_ROW | DataTableContainer.TOOLBAR_REMOVE_ROWS | DataTableContainer.TOOLBAR_UNDO | DataTableContainer.TOOLBAR_REDO
box.set_empty_text("No units")
box.set_status_message("Loaded")
box.get_toolbar().add_child(Button.new())
add_child(box)

# The container does not own the history: remove it, then free it.
box.undo_redo = null
history.free()
```

```csharp
var box = new DataTableContainer();
box.Table = units;
var history = new UndoRedo(); // The box does not own it.
box.UndoRedo = history;
box.ToolbarButtons = DataTableContainer.ToolbarButton.AddRow | DataTableContainer.ToolbarButton.RemoveRows | DataTableContainer.ToolbarButton.Undo | DataTableContainer.ToolbarButton.Redo;
box.SetEmptyText("No units");
box.SetStatusMessage("Loaded");
box.GetToolbar().AddChild(new Button());
AddChild(box);

// The container does not own the history: remove it, then dispose it.
box.UndoRedo = null;
history.Dispose();
```

## Platforms

`DataTable` is plain core code without threads or files: it works on Windows, Linux, macOS, Android, iOS and in the Web export.

## Further

- [DataTable](Class-DataTable), [DataTableSchema](Class-DataTableSchema), [DataTableColumn](Class-DataTableColumn) and [DataTableValidation](Class-DataTableValidation) class references
- [Data schemas](Data-Schemas): the rules of the columns
- [CSV](CSV): the CSV resource
- Limit: `find_row()` fills its index in a const method, so it is not safe to call from several threads at once.
- Issue: [#478](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/478)

## Measurements

Windows, release editor build with tests, one run.

| Operation | Data | Time |
|---|---|---|
| Append rows (`add_row()`, 3 cells set per row) | 100k rows × 10 columns | 118.6 ms |
| `create_from_records()` | 100k × 3 | 109.3 ms |
| `create_from_csv()` | 100k × 3 | 48.1 ms |
| `sort_rows()` by an `int` column | 100k rows | 58.5 ms |
| `get_column_values()` | 100k rows | < 0.1 ms |
| Save `.tres` | 100k × 3 | 112.2 ms |
| Load `.tres` | 100k × 3 | 122.7 ms |

### Text columns (#530)

Windows 11, AMD Ryzen 9 9900X, editor build with tests and .NET, one run. 10 text columns of ~40 characters plus a key column.

| Operation | Rows | Before (#478) | After (#530) |
|---|---|---|---|
| Table memory (`add_rows()`) | 10k | 19.5 MB | 4.4 MB |
| Table memory (`add_rows()`) | 100k | 194.3 MB | 43.5 MB |
| Table memory (`set_cell()` per cell) | 100k | 194.3 MB | 53.0 MB |
| `add_rows()` | 100k | 261 ms | 320-380 ms |
| `set_cell()` for every cell | 100k | 867 ms | 888 ms |
| `get_cell()` for every cell (1.1M) | 100k | 298 ms | 252 ms |
| `get_column_values()` of 11 text columns | 100k | < 0.1 ms | 137-193 ms |
