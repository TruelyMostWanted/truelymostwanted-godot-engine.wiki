# Data tables

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#478](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/478) [#480](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/480) [#537](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/537) and 2 more [!606](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/606)

Keep rows of game data in one typed table: the units of a strategy game, the items of a shop, the rows of a CSV file or the records of a JSON array. A `DataTable` has columns with a type (`int`, `float`, `String`, `bool`, any other type, or any `Variant`), converts the values you put in, and tells you when something changed. Rows do not need every cell: a cell that a row does not have is **absent**, not `null`, so optional keys of a JSON record survive a round trip.

To show a table on screen with sorting, selection and cell editing, use the [Data Grid](Data-Table-Grid).

The columns of a table are the columns of a [DataLayout](Class-DataLayout): a name and a type per column, and an optional key column. Two tables can share one layout, and the same layout types the cells that a text file holds only as text.

The snippets below are in the test-project folder [`data-tables`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/data-tables), whose `scenes/example_gd.tscn` and `scenes/example_cs.tscn` run them in order.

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
9\. [Records and JSON](#records-and-json)<br>
10\. [Formats](#formats)<br>
11\. [Share columns with a layout](#share-columns-with-a-layout)<br>
12\. [Columns from a class](#columns-from-a-class)<br>
13\. [Arrays](#arrays)<br>
&emsp;13.1\. [Plain C# classes](#plain-c-classes)<br>
&emsp;13.2\. [In the editor](#in-the-editor)<br>
14\. [Row header and matrix tables](#row-header-and-matrix-tables)<br>
&emsp;14.1\. [Key types](#key-types)<br>
&emsp;14.2\. [Matrix tables](#matrix-tables)<br>
&emsp;14.3\. [How the key column is marked in files](#how-the-key-column-is-marked-in-files)<br>
&emsp;14.4\. [Ask a file for its key column](#ask-a-file-for-its-key-column)<br>
&emsp;14.5\. [Limits](#limits)<br>
15\. [Grid: header editing, filter, drops and enums](#grid-header-editing-filter-drops-and-enums)<br>
16\. [Container: toolbar, search, status bar and undo](#container-toolbar-search-status-bar-and-undo)<br>
17\. [Saving to .res and .tres](#saving-to-res-and-tres)<br>
18\. [Load large tables in the background](#load-large-tables-in-the-background)<br>
&emsp;18.1\. [In the editor](#in-the-editor-1)<br>
19\. [Undo, redo and editing large files](#undo-redo-and-editing-large-files)<br>
&emsp;19.1\. [In the Data Table dock](#in-the-data-table-dock)<br>
&emsp;19.2\. [Platforms](#platforms)<br>
20\. [Platforms](#platforms-1)<br>
21\. [Further](#further)<br>
22\. [Measurements](#measurements)<br>
&emsp;22.1\. [Text columns (#530)](#text-columns-530)<br>
&emsp;22.2\. [Row header and matrix tables (#552)](#row-header-and-matrix-tables-552)<br>
&emsp;22.3\. [Saving to .res and .tres](#saving-to-res-and-tres-1)<br>
&emsp;22.4\. [Background loading (#554)](#background-loading-554)<br>
&emsp;22.5\. [Undo, redo and editing large files (#555)](#undo-redo-and-editing-large-files-555)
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

In C#, `AsInt64Array()` copies the column. To read it without a copy, see [Packed Array Views](Packed-Array-Views).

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
| `columns_changed()` | a column was added, removed, renamed or retyped, or the layout changed |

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

`find_rows()` returns the rows whose cell equals a value. `sort_rows()` sorts the data itself; the sort is stable and absent cells come last. `validate()` checks the key column: with `key_column` set, a row without a key and a repeated key are problems. It returns a [DataResult](Class-DataResult) that lists each problem, with its row, as a warning.

**GDScript**
```gdscript
var strong: PackedInt32Array = units.find_rows(hp_column, 45)
units.sort_rows(hp_column, DataTable.SORT_ORDER_DESCENDING)

units.key_column = &"id"
var validation: DataResult = units.validate()
print("Issues: ", validation.get_warnings().size())
```

**C#**
```csharp
int[] strong = units.FindRows(hpColumn, 45);
units.SortRows(hpColumn, DataTable.SortOrder.Descending);

units.KeyColumn = "id";
DataResult validation = units.Validate();
GD.Print("Issues: ", validation.GetWarnings().Length);
```

`set_column_type()` changes the type of a column and returns a `DataResult` whose warnings list the cells that did not convert; those cells are absent afterwards.

## Find a row by its key

- Set `key_column` to the column that identifies a row, such as `id`. Only a `String`, `StringName`, `int` or untyped column can be the key column.
- `find_row(key)` returns the first row with that key, or `-1`.
- The first call builds an index of the keys. Every change of rows, cells or columns drops it, so lookups between changes are fast.
- `key_column` does not make the key unique. `validate()` reports repeated keys.

**GDScript**
```gdscript
units.key_column = &"id"
var knight_row: int = units.find_row(2)  # 1
```

**C#**
```csharp
units.KeyColumn = "id";
int knightRow = units.FindRow(2);  // 1
```

## Records and JSON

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

## Formats

A table has one file format of its own, the binary `.gdtable` file ([Binary table format](Binary-Table-Format)): `ResourceSaver.save(table, "user://units.gdtable")` writes it and `load()` reads it back. The text formats are written and read by the serializer classes of their modules. The rows of the table are the records.

| Format | Extension | Write | Read |
|---|---|---|---|
| JSON | `.json` | [JSONSerializer](Class-JSONSerializer) | [JSONDeserializer](Class-JSONDeserializer) |
| CSV | `.csv`, `.tsv` | [CSVSerializer](Class-CSVSerializer) | [CSVDeserializer](Class-CSVDeserializer) |
| INI | `.ini` | [INISerializer](Class-INISerializer) | [INIDeserializer](Class-INIDeserializer) |
| XML | `.xml` | [XMLSerializer](Class-XMLSerializer) | [XMLDeserializer](Class-XMLDeserializer) |
| YAML | `.yaml`, `.yml` | [YAMLSerializer](Class-YAMLSerializer) | [YAMLDeserializer](Class-YAMLDeserializer) |
| TOML | `.toml` | [TOMLSerializer](Class-TOMLSerializer) | [TOMLDeserializer](Class-TOMLDeserializer) |
| SQLite | `.db`, `.sqlite` | [SQLite](SQLite) | [SQLite](SQLite) |
| Binary | `.gdtable` | `ResourceSaver.save()` | `load()`, [DataTableReader](Class-DataTableReader) |

- `serialize_to_file(path, rows)` writes a file, `serialize(rows)` returns the text. Both take an optional options object of the module (`CSVOptions`, `JSONOptions`, ...).
- `deserialize_from_file(path)` returns an `Array` of records. `DataTable.create_from_records()` makes a table of them.
- Text formats without types (CSV, INI, XML) give every cell as a `String`. Set `layout` in the options of the module to type the cells: `CSVOptions.layout = table.layout`.
- A table with a `key_column` is written by the formats that key their records as a dictionary of records.

**GDScript**
```gdscript
var item_records: Array = [{ "Id": 1, "Name": "Sword" }, { "Id": 2, "Name": "Shield" }]
JSONSerializer.serialize_to_file("user://items.json", item_records)
CSVSerializer.serialize_to_file("user://items.csv", item_records)
YAMLSerializer.serialize_to_file("user://items.yaml", item_records)
print(CSVSerializer.serialize(item_records))

var loaded_rows: Array = CSVDeserializer.deserialize_from_file("user://items.csv")
var items := DataTable.create_from_records(loaded_rows)
print("Loaded rows: ", items.get_row_count())

# Type the cells with the layout of a table.
var options := CSVOptions.new()
options.layout = DataLayout.create_from_record({ "Id": 0, "Name": "" })
var typed_rows: Array = CSVDeserializer.deserialize_from_file("user://items.csv", null, options)
```

**C#**
```csharp
var itemRecords = new Array<Dictionary> { new Dictionary { { "Id", 1 }, { "Name", "Sword" } }, new Dictionary { { "Id", 2 }, { "Name", "Shield" } } };
JsonSerializer.SerializeToFile("user://items.json", itemRecords);
CsvSerializer.SerializeToFile("user://items.csv", itemRecords);
YamlSerializer.SerializeToFile("user://items.yaml", itemRecords);
GD.Print(CsvSerializer.Serialize(itemRecords));

Array loadedRows = CsvDeserializer.DeserializeFromFile("user://items.csv").AsGodotArray();
DataTable items = DataTable.CreateFromRecords(loadedRows);
GD.Print("Loaded rows: ", items.GetRowCount());

// Type the cells with the layout of a table.
var options = new CsvOptions { Layout = DataLayout.CreateFromRecord(new Dictionary { { "Id", 0 }, { "Name", "" } }) };
Variant typedRows = CsvDeserializer.DeserializeFromFile("user://items.csv", default, options);
```

Limits:

- A serializer writes canonical text: no comments. A comment in a hand-written file is gone after a save.
- A cell that does not convert to the type of its column keeps its text and adds a warning to the `DataResult` of the `try_` call.
- A table of objects with a nested object gets one column per field (`reward.gold`); see [Arrays](#arrays).
- To read a large file row by row, use [DataTableReader](Class-DataTableReader).

## Share columns with a layout

A new table has no `layout` (`null`); the first `add_column()` creates the table's own one, which `duplicate()` copies with the table. Assign a saved [DataLayout](Class-DataLayout) (`.tres`) to give several tables the same columns:

- A column added to one table appears in all of them.
- A column you add or remove in the layout adds or removes it in the table.
- Cells follow their column, or a column of the same name when you assign another layout.
- A `key_column` set on a table with a saved, shared layout copies the layout first, so the other tables do not change.

**GDScript**
```gdscript
var shared := DataLayout.create_from_record({ "id": 0, "name": "" })
var heroes := DataTable.new()
heroes.layout = shared
var villains := DataTable.new()
villains.layout = shared
heroes.add_column(&"level", TYPE_INT)
print("Villain columns: ", villains.get_column_count())  # 3
```

**C#**
```csharp
DataLayout shared = DataLayout.CreateFromRecord(new Dictionary { { "id", 0 }, { "name", "" } });
var heroes = new DataTable();
heroes.Layout = shared;
var villains = new DataTable();
villains.Layout = shared;
heroes.AddColumn("level", Variant.Type.Int);
GD.Print("Villain columns: ", villains.GetColumnCount());  // 3
```

A table saved as `.tres` stores its cells per column, with the absent rows of each column.

## Columns from a class

- `DataLayout.create_from_class()` makes one column per stored property of a class, without an instance.
- Pass the class name or a `Script`. `DataLayout.create_from_array()` takes a typed `Array` of the class; an empty typed array works too.
- `DataMapperOptions.selection` picks the columns.
- An enum variable becomes an `int` column of the kind `KIND_ENUM` with its names.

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
var typed: Array[Item] = []
var layout := DataLayout.create_from_array(typed)  # or DataLayout.create_from_class(Item)
var items := DataTable.new()
items.layout = layout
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
var items = new DataTable { Layout = DataLayout.CreateFromClass("Item") };
```

## Arrays

A typed array of resources is a table, and a table fills a typed array.

- `DataTable.create_from_array(array, layout = null, options = null)` makes one column per stored property of the element class (see above) and one row per element. An empty typed array gives the columns and no rows. `row_name` is the class name.
- The column names are in snake_case (`ItemName` of a C# class is `item_name`). `DataMapperOptions.name_case` gives another case.
- `DataMapperOptions.selection` chooses the columns. A nested resource is one column per field (`reward.gold`).
- `table.fill_array(target)` clears the typed `target` and adds one instance per row. An `Array[Dictionary]` or an untyped array gets one record per row.
  - A cell that is absent, and a property without a column, keep the default of the property.
  - A cell is converted to the type of its property (`"55"` for an `int`). One that does not convert keeps the default.
  - A column without a property is ignored. Each case prints one warning per column.
- Without a table: `CSVSerializer.serialize_to_file(path, items)` and `CSVDeserializer.deserialize_from_file_into(path, target)` (and the same of the other formats) write and read the elements directly.
- A resource property is the path of the resource (`res://icon.svg`). One without a path is an absent cell.
- The elements must be of a `RefCounted` class.

**GDScript**
```gdscript
var items: Array[Item] = [Item.new(), Item.new()]
var table := DataTable.create_from_array(items)
CSVSerializer.serialize_to_file("user://items.csv", items)

var loaded: Array[Item] = []
CSVDeserializer.deserialize_from_file_into("user://items.csv", loaded)
table.fill_array(loaded)

# Only some columns.
var options := DataMapperOptions.new()
options.selection = PropertySelection.new()
options.selection.properties = PackedStringArray(["item_name", "price"])
var small := DataTable.create_from_array(items, null, options)
```

**C#**
```csharp
var items = new Godot.Collections.Array<Item> { new Item(), new Item() };
DataTable table = DataTable.CreateFromArray((Godot.Collections.Array)items);
CsvSerializer.SerializeToFile("user://items.csv", items);

var loaded = new Godot.Collections.Array<Item>();
CsvDeserializer.DeserializeFromFileInto("user://items.csv", loaded);
table.FillArray((Godot.Collections.Array)loaded);

// Only some columns.
var options = new DataMapperOptions { Selection = new PropertySelection { Properties = new[] { "item_name", "price" } } };
DataTable small = DataTable.CreateFromArray((Godot.Collections.Array)items, null, options);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/data_table.hpp>

TypedArray<Item> items;
Ref<DataTable> table = DataTable::create_from_array(items);

TypedArray<Item> loaded;
table->fill_array(loaded);
```

### Plain C# classes

`DataTableExtensions` (GodotSharp) does the same for classes that are no Godot types. The columns are the public properties with a public getter and setter, in declaration order, whose type is a Variant type. It uses reflection.

```csharp
public class Unit { public long Id { get; set; } public string Name { get; set; } = ""; public int Hp { get; set; } }

var units = new List<Unit> { new() { Id = 1, Name = "Archer", Hp = 40 } };
DataTable table = units.FromEnumerable();
List<Unit> back = table.ToList<Unit>();
```

### In the editor

Right-click an `Array` property in the Inspector: **Serialize As** writes it as a file in a format, **Deserialize From...** reads a file into it. See [Serialize As and Deserialize From](Serialize-As-And-Deserialize-From).

## Row header and matrix tables

A lookup table has labels on both axes: damage type × armor type, level × stat, item × locale. The row label is the **key column** of the table. It stays in the pinned gutter of the grid while you scroll right, and `find_row()`-style lookups use it.

- `DataTable.key_column` names the key column. Empty: no row header, the data is not moved.
- The key column is the `key_column` of the layout, so a table and its layout agree.
- A key must be unique: `validate()` reports a repeated key, and `get_value()` takes the first row.
- Use it for lookup tables. Use [`find_row()`](Class-DataTable#find_row) for a single key.

![Row header with the keys of a table](images/Data-Tables/row-header-keys.png)

### Key types

- **Allowed:** `String` (default) and `int`. Names, ids and locales are strings; levels, waves and tiers are ints.
- **Not allowed:** `float`, `bool`, vectors, colors, resources and arrays. `create_matrix()` and `key_column` print an error.
- **Enum-like keys:** use a `String` key with the kind `KIND_ENUM` and `enum_names` on its `DataLayoutColumn`. Files store the names.
- **Which type wins:** the type of the layout column, then the type stored in the file, then the type guessed from the text, then `String`.
- A key that does not convert to the key type is a warning and the row has no key.

### Matrix tables

![Matrix table with keys on both axes](images/Data-Tables/matrix-table.png)

- `DataTable.create_matrix()` makes a keyed table with one value column per column key. Each value column has the same type.
- A matrix is a normal keyed table: no own class and no own file format. Set `set_value()` and `get_value()` to read and write cells by key.
- `set_value()` adds a row for a new key. An unknown column is added with the matrix type.

**GDScript**
```gdscript
# 1. Levels 1..50 × stats: int keys.
var levels := DataTable.create_matrix(range(1, 51), ["hp", "attack"], TYPE_INT, 0, &"Level", TYPE_INT)
levels.set_value(10, &"hp", 420)

# 2. Item ids × locales: String keys and values.
var names := DataTable.create_matrix(["sword_01", "shield_02"], ["en", "de"], TYPE_STRING, "", &"Item")
names.set_value("sword_01", &"de", "Schwert")

# 3. Damage types × armor: String keys, float values, from a CSV file with a first column `Key`.
var armor_options := CSVOptions.new()
armor_options.layout = DataLayout.create_from_record({ "Key": "", "Plate": 0.0, "Mail": 0.0 })
var armor := DataTable.create_from_records(CSVDeserializer.deserialize_from_file("res://data/armor.csv", null, armor_options))
armor.key_column = &"Key"
var factor: float = armor.get_value("Fire", &"Plate")
```

**C#**
```csharp
// 1. Levels 1..50 × stats: int keys.
var levels = DataTable.CreateMatrix(new Godot.Collections.Array { 1, 2, 3 }, new string[] { "hp", "attack" }, Variant.Type.Int, 0, "Level", Variant.Type.Int);
levels.SetValue(2, "hp", 420);

// 2. Item ids × locales: String keys and values.
var names = DataTable.CreateMatrix(new Godot.Collections.Array { "sword_01", "shield_02" }, new string[] { "en", "de" }, Variant.Type.String, "", "Item");
names.SetValue("sword_01", "de", "Schwert");

// 3. Damage types × armor: String keys, float values, from a CSV file with a first column `Key`.
var armorOptions = new CsvOptions { Layout = DataLayout.CreateFromRecord(new Dictionary { { "Key", "" }, { "Plate", 0.0 }, { "Mail", 0.0 } }) };
DataTable armor = DataTable.CreateFromRecords(CsvDeserializer.DeserializeFromFile("res://data/armor.csv", default, armorOptions).AsGodotArray());
armor.KeyColumn = "Key";
double factor = armor.GetValue("Fire", "Plate").AsDouble();
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/data_table.hpp>

Array rowKeys;
rowKeys.push_back(1);
rowKeys.push_back(2);
PackedStringArray columnKeys;
columnKeys.push_back("hp");
columnKeys.push_back("attack");

Ref<DataTable> levels = DataTable::create_matrix(rowKeys, columnKeys, Variant::INT, 0, "Level", Variant::INT);
levels->set_value(2, "hp", 420);
```

### How the key column is marked in files

- `DataTable.key_column` is stored in the layout. A keyed format writes the table as a dictionary of records.
- CSV: no marker. Read the file with its deserializer and set `key_column` yourself.
- `.gdtable`: a typed column with the KEY flag. A file with two key flags uses the first.
- SQLite: the primary key of a `WITHOUT ROWID` table.
- The value type of a matrix and the enum names are not in a text file: they come from the layout.

### Ask a file for its key column

`DataTableReader.get_key_column()` returns the key column of an opened file, or an empty name. Use it before `read_row()` to find the keys. Keyed JSON files, SQLite tables `WITHOUT ROWID` and `.gdtable` files with a key column declare one.

**GDScript**
```gdscript
var matrix_path := "user://levels_example.gdtable"
ResourceSaver.save(levels, matrix_path)
var reader := DataTableReader.new()
reader.open(matrix_path)
print(reader.get_key_column()) # Level
reader.close()
```

**C#**
```csharp
const string matrixPath = "user://levels_example.gdtable";
ResourceSaver.Save(levels, matrixPath);
var reader = new DataTableReader();
reader.Open(matrixPath);
GD.Print(reader.GetKeyColumn()); // Level
reader.Close();
```

**C++ (GDExtension)**
```cpp
Ref<DataTableReader> reader;
reader.instantiate();
reader->open("user://levels.gdtable");
print_line(reader->get_key_column());
reader->close();
```

### Limits

- `DataTableGrid.row_header = ROW_HEADER_KEY` on a table without a key column shows the row numbers.
- A duplicate key is drawn with the theme color `row_header_duplicate_color`.

## Grid: header editing, filter, drops and enums

The grid is a [DataTableGrid](Class-DataTableGrid) control; the end of the example and test scripts of the folder use it.

- **Header editing:** `column_edit` is a bit set of `COLUMN_PERMISSION_RENAME` (double click on a title or Shift + F2), `COLUMN_PERMISSION_RETYPE` (click on the type), `COLUMN_PERMISSION_STRUCTURE` (insert and remove columns) and `COLUMN_PERMISSION_RESIZE` (the default). In code, `apply_column_edit(column, COLUMN_ACTION_RENAME, "title")` does the same; `column_edit_requested` reports every edit, and with `commit_edits` the grid changes the table.
- **Filter:** `filter_text` and `filter_column` (or `set_filter()`) show only the matching rows; `get_shown_row_count()` counts them. The table keeps all rows, and `get_view_row()` returns `-1` for a hidden row.
- **Drag and drop:** dropping data on an editable cell writes a value. The default takes a resource path that fits the column. For a node path or the text of a node, override `_get_drop_value(row, column, data)` and return the value, or `null` to refuse the drop.
- **Enum cells:** a column of the kind `KIND_ENUM` with `enum_names` makes the cell editor an `OptionButton` with the names. `table.columns` returns a copy of the list: change it and assign it back.

```gdscript
var columns: Array[DataLayoutColumn] = table.columns
var rank := columns[table.find_column(&"rank")]
rank.kind = DataLayoutColumn.KIND_ENUM
rank.enum_names = PackedStringArray(["bronze", "silver", "gold"])
table.columns = columns
```

- **Read-only lists:** `select_mode = SELECTION_KIND_NONE` selects nothing; clicks are still reported by `cell_clicked`.

## Container: toolbar, search, status bar and undo

[DataTableContainer](Class-DataTableContainer) puts a toolbar, a search field, the grid and a status bar around the grid, and shows a text while the table has no rows. Use `get_grid()`, `get_toolbar()` and `get_status_bar()` to reach the parts.

- **Toolbar:** `toolbar_buttons` is a bit set of `TOOLBAR_ADD_ROW`, `TOOLBAR_REMOVE_ROWS` (the default), `TOOLBAR_UNDO` and `TOOLBAR_REDO`; `toolbar_visible` hides the toolbar. Your own buttons go into `get_toolbar()` and come after the built-in ones. The toolbar is an `HFlowContainer`: when the container is narrow, its buttons wrap to a second line instead of widening the minimum size.
- **Search and status:** `search_visible` shows the search field (Ctrl + F) on its own row below the toolbar; it filters all columns. `status_bar_visible` shows "12 / 340 rows, 2 selected"; `set_status_message("Saved")` adds a message on the right, an empty text clears it.
- **Ctrl + G:** asks for a row number in the status bar and selects that row.
- **Empty text:** `set_empty_text("No units")` is shown over the grid while the table has no rows; an empty text restores "No rows".
- **Undo:** `undo_redo` takes an `UndoRedo` history. Every cell, paste, row and column edit of the grid becomes one undo step (Ctrl + Z, Ctrl + Shift + Z or Ctrl + Y). Without a history the container only emits `undo_requested` and `redo_requested`, and the code answers them. The container does not own the history: set `undo_redo` to `null`, then free it. A removed column gets its `DataLayoutColumn` settings back on undo; a new `table` clears the history.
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

## Saving to .res and .tres

A `DataTable` saved as binary `.res` stores each String and StringName column as the UTF-8 bytes of all its rows plus one offset per row (`PackedByteArray`, `PackedInt32Array`). Saving builds no UTF-32 `String` per cell, so the memory peak while saving stays near the table's resting size. A text `.tres` keeps the readable layout: one `PackedStringArray` per String column, an Array for a StringName column.

- Both layouts load from both kinds of file; files saved by older versions still load.
- The format decides the layout: `.res` is compact, `.tres` stays readable and diff friendly.
- A text column over 2 GiB is not saved in `.res` (error); its cells stay empty and the other columns are saved.
- A column whose offsets do not fit its bytes is dropped on load with an error; the other columns load.
- The UTF-8 bytes are not validated on load; invalid bytes read back as replacement characters.
- `get_column_values()` is unchanged: it returns a `PackedStringArray`.

```gdscript
ResourceSaver.save(table, "user://table.res")
var loaded: DataTable = ResourceLoader.load("user://table.res")
```

```csharp
ResourceSaver.Save(table, "user://table.res");
var loaded = ResourceLoader.Load<DataTable>("user://table.res");
```

```cpp
ResourceSaver::save(table, "user://table.res");
Ref<DataTable> loaded = ResourceLoader::load("user://table.res");
```

## Load large tables in the background

- `DataTableContainer.load_table(path)` fills a new `table` in the background: a worker thread opens and reads the file in chunks of 4096 rows.
- The first rows show after the first chunk. While loading, the grid is not editable or sortable, search is read-only, and Esc calls `cancel_load()`.
- Signals: `load_progressed(progress)` after each chunk, `load_finished(error)` at the end.
- Use it for files too large to load in one step in a frame (large CSV, JSON or `.gdtable`).
- Use `DataTableReader.read_rows()` in your own loop when you process rows without a grid.
- Without threads (Web), the table loads 4 ms per frame on the main thread.

![Data Table dock while a large file loads](images/Data-Tables/large-file-loading.png)

### In the editor

- A JSON, CSV, YAML, TOML, INI or XML file larger than `filesystem/data_tables/document_limit_mb` (4 MiB) opens in the Data Table dock and loads in the background; it is editable once loaded (a load that failed stays read-only). This applies to the FileSystem dock, Quick Open, Find in Files, File > Open in the Script editor, drag and drop, and restored tabs.
- FileSystem > "Open as Text" opens it there too, with a note that the file is too large for the text editor.
- Such files are editable and save in the background: see [Undo, redo and editing large files](#undo-redo-and-editing-large-files).

![A large file after an edit: the tab shows (*), undo is enabled](images/Data-Tables/large-file-edited.png)

**GDScript**
```gdscript
var box := DataTableContainer.new()
add_child(box)
box.load_progressed.connect(func(progress: float) -> void: print("%d %%" % (progress * 100)))
box.load_finished.connect(func(error: int) -> void: print("finished: ", error_string(error)))
if box.load_table("user://items.csv") != OK:
	print("cannot open the file")
```

```gdscript
var reader := DataTableReader.new()
var table := DataTable.new()
reader.open("user://items.gdtable")
while reader.read_rows(table, 4096, 4000) == OK:
	pass # about 4 ms per call; the table holds the rows so far
```

**C#**
```csharp
var box = new DataTableContainer();
AddChild(box);
box.LoadFinished += (error) => GD.Print("finished: ", error);
box.LoadTable("user://items.csv");
```

```csharp
var reader = new DataTableReader();
var table = new DataTable();
reader.Open("user://items.gdtable");
while (reader.ReadRows(table, 4096, 4000) == Error.Ok)
{
}
```

**C++ (GDExtension)**
```cpp
DataTableContainer *box = memnew(DataTableContainer);
add_child(box);
box->connect("load_finished", callable_mp(this, &MyNode::_on_load_finished));
box->load_table("user://items.csv");
```

```cpp
Ref<DataTableReader> reader;
reader.instantiate();
Ref<DataTable> table;
table.instantiate();
reader->open("user://items.gdtable");
while (reader->read_rows(table, 4096, 4000) == OK) {
}
```

- `load_finished(OK)`: all rows are loaded.
- `load_finished(ERR_SKIP)`: cancelled with `cancel_load()`; the rows read so far stay in `table`.
- Any other error: the rows before the error stay in `table`.

## Undo, redo and editing large files

Every edit of a table can be undone: build a [DataOperation](Class-DataOperation), apply it, revert it to undo, apply it again to redo.

- **Build:** `DataOperation.set_cells()`, `insert_rows()`, `remove_rows()`, `order_rows()` and the column constructors. Each stores only what it changes.
- **Apply:** `table.apply_operation(op)` does the edit and emits the usual signals. Applied again after a revert, it redoes the edit.
- **Revert:** `table.revert_operation(op)` undoes the edit.
- **Group:** `DataOperation.group([a, b])` applies both and reverts both in one step.
- **Merge:** `op.merge(next)` joins two edits of the same cell: the first old value and the last new value stay.
- **LIFO:** revert the newest operation first. Reverting an older one after a row or column count change returns `ERR_INVALID_DATA`.
- **Loading:** while a background load fills the table, `apply_operation()` returns `ERR_BUSY`.
- **Errors:** a value that does not convert returns `ERR_INVALID_DATA`, a bad row or column `ERR_PARAMETER_RANGE_ERROR`, an applied operation applied again `ERR_ALREADY_IN_USE`.

**GDScript**
```gdscript
var edit: DataOperation = DataOperation.set_cells(PackedInt32Array([1]), PackedInt32Array([2]), [55])
units.apply_operation(edit)   # hp of the knight is 55
units.revert_operation(edit)  # undo: the old hp is back
units.apply_operation(edit)   # redo

var add_scout: DataOperation = DataOperation.insert_rows(3, [{ "id": 4, "name": "Scout" }])
var fill_hp: DataOperation = DataOperation.set_cells(PackedInt32Array([3]), PackedInt32Array([2]), [35])
var both: DataOperation = DataOperation.group([add_scout, fill_hp])
units.apply_operation(both)
units.revert_operation(both)  # one step: the row and the cell are gone
```

**C#**
```csharp
var edit = DataOperation.SetCells(new int[] { 1 }, new int[] { 2 }, new Array { 55 });
units.ApplyOperation(edit);   // hp of the knight is 55
units.RevertOperation(edit);  // undo: the old hp is back
units.ApplyOperation(edit);   // redo

var addScout = DataOperation.InsertRows(3, new Array<Dictionary> { new Dictionary { { "id", 4 }, { "name", "Scout" } } });
var fillHp = DataOperation.SetCells(new int[] { 3 }, new int[] { 2 }, new Array { 35 });
var both = DataOperation.Group(new Array<DataOperation> { addScout, fillHp });
units.ApplyOperation(both);
units.RevertOperation(both);  // one step: the row and the cell are gone
```

**C++ (GDExtension)**
```cpp
Ref<DataOperation> edit = DataOperation::set_cells(PackedInt32Array({ 1 }), PackedInt32Array({ 2 }), Array{ 55 });
units->apply_operation(edit);   // hp of the knight is 55
units->revert_operation(edit);  // undo: the old hp is back
units->apply_operation(edit);   // redo
```

### In the Data Table dock

- **Text files:** undo and redo give a JSON, CSV or INI file its exact text back, spacing and number spelling included. Each step keeps only the part of the text it changed.
- **Large edits ask first:** an edit that keeps more than `filesystem/data_tables/undo_confirm_mb` (32 MiB) for undo (removed rows, a removed column, a retyped column) asks before it runs. `0` never asks.
- **Refused edits:** a taken column name or a value that does not convert shows a toast; nothing changes and nothing is recorded.
- **Large files:** a file above `document_limit_mb` is editable once loaded and saves in the background. A load that stopped with an error stays read-only, so a partial table never overwrites the file. A failed save keeps the old file (`<path>.tmp`, then rename). A compact JSON or XML file stays compact and an indented one keeps its indent.

### Platforms

- **Web:** without threads, the background save runs on the main thread one frame after Save, so "Saving" shows first; the frame of the save itself is long for large files. The editor does not run on the Web, so this does not apply to a game.

## Platforms

`DataTable` is plain core code without threads or files: it works on Windows, Linux, macOS, Android, iOS and in the Web export.

## Further

- [DataTable](Class-DataTable), [DataLayout](Class-DataLayout), [DataLayoutColumn](Class-DataLayoutColumn) and [DataResult](Class-DataResult) class references
- [Binary table format](Binary-Table-Format): the `.gdtable` file, layouts and byte layout
- [CSV](CSV): the CSV file resource
- Limit: `find_row()` fills its index in a const method, so it is not safe to call from several threads at once.
- Issue: [#478](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/478)

## Measurements

Windows, release editor build with tests, one run.

| Operation | Data | Time |
|---|---|---|
| Append rows (`add_row()`, 3 cells set per row) | 100k rows × 10 columns | 118.6 ms |
| `create_from_records()` | 100k × 3 | 109.3 ms |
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

### Row header and matrix tables (#552)

Expected: the key cache (key to row) of `find_row()` is built once per table change and costs about 64 bytes per row for int keys, about 100 bytes per row for short String keys (estimate from the hash map entry plus the Variant; not measured yet).

| Rows | Key type | Expected | Measured |
|---|---|---|---|
| 100000 | int | about 6 MB | to fill |
| 100000 | String (8 chars) | about 10 MB | to fill |

Machine and build type (Windows, editor `dev_build` or template_release) go with the measured values.

### Saving to .res and .tres

100,000 rows, 3 long text columns. Windows 11, editor mono build (tests=yes), 2 runs each.

| Case | Expected | Measured |
|---|---|---|
| .tres file | 66.2 MB (unchanged) | 66.2 MB |
| .tres save peak | 1417.0 MB (unchanged) | 1417.0 MB |
| .res file | 66.3 MB | 66.3 MB |
| .res save peak | 201.9 MB | 201.9 MB |
| .res save over resting | 65.6 MB | 65.6 MB |
| .res load | ~30 ms | 27-28 ms |

### Background loading (#554)

Windows 11 desktop, `editor.x86_64.mono` dev build (`build.ps1`), headless, worker path, one process per case, 2 runs each. 5 columns (int, String, float, int, bool). The first frame includes the `load_table()` call; headless frame pacing is about 16 ms.

| Case | File | Expected first frame | Measured first frame | Expected longest frame | Measured longest frame | Measured total | Memory (final / peak) |
|---|---|---|---|---|---|---|---|
| CSV 10 000 rows | 294 KiB | < 50 ms | 19 ms | < 33 ms | 19 ms | 34-35 ms | 1.9 / 2.3 MiB |
| CSV 100 000 rows | 3.2 MiB | < 100 ms | 20-22 ms | < 33 ms | 20-22 ms | 194-195 ms | 7.1 / 7.6 MiB |
| JSON 10 000 rows | 694 KiB | < 50 ms | 19-21 ms | < 33 ms | 19-21 ms | 35-36 ms | 1.9 / 2.3 MiB |
| JSON 100 000 rows | 7.1 MiB | < 100 ms | 20 ms | < 33 ms | 20 ms | 339 ms | 7.1 / 7.6 MiB |

- `load_table()` returns in under 1 ms (expected < 2 ms; measured 0.4-0.9 ms). Before the file opened on the worker it took 7-18 ms on the main thread.
- The peak is 1.07x the final table, under the expected 2x.
- YAML, TOML, INI and XML files that are parsed as a whole parse on the worker too. The status says "Reading" and the progress stays at 0 until the parse ends.

### Undo, redo and editing large files (#555)

Windows 11 x86_64, editor build (mono, tests=yes, MSVC), `--headless --test`, 100k-row tables. Expected first, then measured.

| Check | Expected | Measured |
|---|---|---|
| edit + undo + redo of one cell | < 1 ms | 2-4 µs |
| size of one operation, own part (without the RefCounted state) | < 200 B | 144 B (88 B object + 56 B payload); RefCounted adds 336 B on MSVC |
| kept for undo, remove an int column of 100,000 rows (estimated before the apply) | 800 KB | 800,520 B |
| kept for undo, remove 10,000 of those rows | 80 KB + row list | 120,512 B |
| remove + undo a column of 100,000 rows, grid shown (unit test) | < 50 ms | 0.47 ms / 0.57 ms |
| remove column 0 of the 100k CSV in the dock, max frame gap over 2 s (playtest pt_555, editor debug-info build) | <= 33 ms (r2 playtest: 198 ms) | 24, 44, 93, 45, 26 ms over 5 runs |
| edit + undo + save of a 3000-row file, four layouts and CSV (unit test) | identical bytes | identical |
| paste 10,000 cells, then undo and redo | < 16 ms, < 1 MiB | not measured |
| first edit of an int column during a background save | < 2 ms, +0.8 MB | not measured |
| save of the 100k CSV in the background, longest frame | <= 33 ms | not measured (playtest) |

The 93 ms frame of the playtest ran outside the feature (no node, queued call or timer above 3 ms in the process phase).
