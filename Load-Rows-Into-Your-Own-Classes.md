# Load rows into your own classes

Load the rows of a table file (CSV, TSV, JSON, INI, XML, YAML, TOML, `.gdtable`, SQLite) straight into objects of a class you write yourself, in GDScript, C# or C++. Your class is the schema: its members are the columns. The `Item` used below is only an example (#471); the engine has no item class.

- C#: `DataTableRows<T>` with a source generator (this page, below).
- GDScript and C++: `DataTable.load_array()` into a typed `Array[T]` (section below).
- Why not a `Dictionary` per row: measured in #588, see `## Measurements`.

<!-- toc -->
**Contents**

1\. [GDScript and C++](#gdscript-and-c)<br>
&emsp;1.1\. [GDScript](#gdscript)<br>
&emsp;1.2\. [C++ (module or GDExtension)](#c-module-or-gdextension)<br>
&emsp;1.3\. [Hot reload](#hot-reload)<br>
2\. [C#: DataTableRows<T>](#c-datatablerowst)<br>
&emsp;2.1\. [Mark the class](#mark-the-class)<br>
&emsp;2.2\. [Load and save](#load-and-save)<br>
&emsp;2.3\. [Pages and keys](#pages-and-keys)<br>
&emsp;2.4\. [Platforms](#platforms)<br>
3\. [Measurements](#measurements)
<!-- /toc -->

## GDScript and C++

### GDScript

- `DataTable.load_array(path, target, options, validation)` fills an `Array[Item]`: one object per row, no `DataTable` and no `Dictionary` in between.
- A column is matched to a property of the class by name (`@export`). A column without a property is ignored; a property without a column keeps its default.
- Enum properties read the member name in any spelling (`WEAPON`, `Weapon`, `two handed`) or its number.
- Pass a `DataTableValidation` to get unknown columns, missing columns and cells that do not convert (with the first row) as issues instead of warnings. It is ignored for `Array[Dictionary]`.

```gdscript
class_name ShopItem extends Resource
enum ItemType { WEAPON, ARMOR, POTION }
@export var id: int
@export var item_name: String
@export var item_type: ItemType
@export var weight: float

var items: Array[ShopItem] = []
var validation := DataTableValidation.new()
DataTable.load_array("res://items.csv", items, null, validation)
for i in validation.get_issue_count():
	print(validation.get_issue_message(i))
```

Find a loaded object by its key with `DataTableArrayIndex` (built on the first lookup, rebuilt after a change; a key set to a new value is found after `rebuild()`):

```gdscript
var index := DataTableArrayIndex.create(items, &"id")
var sword: ShopItem = index.get_by_key(1001)
print(index.has_key(9999))
```

Read rows without an object per row: `read_each_into` fills one reused object and calls your callback for each row. **Do not keep the object**; copy what you need. Return `true` from the callback to stop. An absent cell gets back the value the property had before the first row.

```gdscript
var reader := DataTableReader.new()
reader.open("res://items.csv")
var row := ShopItem.new()
var total := 0.0
reader.read_each_into(row, func(item: ShopItem) -> bool:
	total += item.weight
	return false)
```

For tools in C# and for large files, `read_columns(count)` returns one typed packed array per column and page, `get_absent_cells(column)` the absent bitmap (valid until the next `read_columns`), and `DataTable.set_column_values(column, values, absent)` saves a column without a `Dictionary` per row.

### C++ (module or GDExtension)

```cpp
Array items;
items.set_typed(Variant::OBJECT, StringName("Item"), Variant()); // a native class by name; a script class by its Script
Ref<DataTableValidation> validation;
validation.instantiate();
DataTable::load_array("res://items.csv", items, Ref<SerializerOptions>(), validation);
Ref<DataTableArrayIndex> index = DataTableArrayIndex::create(items, "id");
Variant sword = index->get_by_key(1001);

Ref<DataTableReader> reader;
reader.instantiate();
reader->open("res://items.csv");
Ref<Item> row;
row.instantiate();
reader->read_each_into(row.ptr(), callable_mp_static(&on_row)); // static bool on_row(Object *p_row); do not keep p_row
```

A native class gets its values through the setter of the property (a pointer call for int, float, bool); a setter that returns a value is called normally. A GDScript or C# class goes through `Object::set()`, so `set` setters and `_set()` run.

In a GDExtension (godot-cpp), the same call reads into a typed array of your own native class. This is the code of the test folder `user-class-rows-gdextension` in the [test project](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/unit-test-projects/load-rows-into-your-own-classes/native):

```cpp
Array ShopItemNative::load_rows(const String &p_path) {
	Array rows = Array(Array(), Variant::OBJECT, StringName("ShopItemNative"), Variant());
	Error error = DataTable::load_array(p_path, rows);
	ERR_FAIL_COND_V_MSG(error != OK, Array(), "load_array failed.");
	return rows;
}
```

godot-cpp has no 4.8 branch yet: build against `master` with the API dumped from this engine (`--dump-extension-api`).

![Editor Output panel: three ShopItem objects loaded, a DataTableArrayIndex lookup for Sword, has_key false, total weight 15.7](images/Load-Rows-Into-Your-Own-Classes/rows-into-shop-items.png)

### Hot reload

When a GDScript class gets a new property, the next `load_array()` fills it. Free the old rows first: a script cannot reload while instances exist.

## C#: DataTableRows<T>

Load a data file into objects of your own C# class and save them back. Works for every `DataTable` format (CSV, JSON, INI, XML, YAML, TOML, `.gdtable`, SQLite). No reflection and no delegates: a source generator writes the column code, so it is safe for AOT and iOS.

### Mark the class
- The class is `partial` (so are its containing types), not generic, and has `[DataTableRow]`; records and structs are not supported (GD0501). It can be a plain class, a `RefCounted` or a `Resource`, with a public parameterless constructor.
- Columns are the public fields and properties (getter and setter) of integer types, `float`, `double`, `bool`, `string`, `StringName` and enums. `[IgnoreMember]` skips one. Members of base classes come first; a member that hides one of the base (`new`) replaces its column.
- A public settable member of another type (`int?`, `Vector2`, `decimal`, `char`, collections) is skipped with the warning GD0502; two members with the same column name give GD0503.
- `[DataTableRowColumn("item_name")]` sets the file column name; columns match ignoring case. `KeyColumn = nameof(Id)` names the key for `GetByKey()`.

```csharp
public enum ItemType { Weapon, Armor, Potion }

[DataTableRow(KeyColumn = nameof(Id))]
public partial class Item
{
    public long Id;
    [DataTableRowColumn("item_name")]
    public string Name = "";
    public ItemType ItemType;
    public int BuyPrice;
}
```

### Load and save
```csharp
List<Item> items = DataTableRows.LoadAll<Item>("user://items.csv");
Item[] array = DataTableRows.LoadArray<Item>("user://items.json");
DataTableRows.SaveAll<Item>(items, "user://items.yaml");
```
- `Open<T>()`, `LoadAll<T>()`, `LoadArray<T>()` and `SaveAll<T>()` are static methods of the non-generic `DataTableRows` class; `Open<T>()` returns a `DataTableRows<T>`.
- `LoadAll()` and `LoadArray()` return `null` if the file does not read.
- An enum is read by member name (ignoring case) or number and written as its name.
- A column the file lacks keeps the value of the constructor. A file column without a member is ignored. An absent cell, or a cell that does not convert to the member type, gives the default of the type (not the constructor value).
- The file column is converted to the member type in place; a cell that does not convert (text in an integer column, a float with a fraction in an integer column) gives the default of the type. `rows.Warnings` lists the columns with such cells (one entry per column); `LoadAll()` prints them as warnings.
- `SaveAll()` builds one dictionary per row, in chunks of 1024.

### Pages and keys
```csharp
using DataTableRows<Item> rows = DataTableRows.Open<Item>("user://items.json");
List<Item> page = rows.ReadPage(100);
Item sword = rows.GetByKey(12);
```
- `RowCount`, `Position` (clamped to 0 to `RowCount`) and `IsEof` follow `ReadPage()`.
- `GetByKey()` throws `InvalidOperationException` if the class has no `KeyColumn`, and `ObjectDisposedException` after `Dispose()`.
- The engine reads the whole file into typed columns once; each column comes over in one call, `T` is built from them in C#. `Open()` does not stream: the file is in memory until `Dispose()`.

### Platforms
Windows, Linux, macOS, Android, iOS and Web: the same code path; the generator replaces reflection.

## Measurements

#588, CSV 100,000 rows, 10-field `Item` class. Expected values were written before measuring. Machine: Ryzen 9 9900X, Windows 11, editor release build with Mono, for both GDScript and C# rows.

GDScript: median of 5 runs after one warm-up.

| Case | Expected ms | Measured ms |
|---|---|---|
| `read_row()` + `item.set(key, value)` loop | 600.5 | 680.9 |
| `CSVReader.read_records()` + GDScript set loop | 550.4 | 800.2 |
| `DataTable.load_array(path, Array[Item])` | 400.6 | 315.3 |
| Flyweight (one reused object) | 140.4 | 91.2 |
| Parse only (no objects) | 35.2 | 57.4 |

`load_array` is 2.2x faster than the `read_row()` loop and 2.5x faster than `read_records()`; the flyweight is 7.5x faster than the loop.

C#: building objects on the C# side from typed columns (`DataTableRows<T>`) took 232 ms, against 366 ms for one call per cell and 1,639 ms for a `Dictionary` per row. No expected values were recorded for these cases.

| Case | Expected ms | Measured ms |
|---|---|---|
| `DataTableRows<T>`: objects from typed columns | 351 | 232 |
| One call per cell | 1051 | 366 |
| `Dictionary` per row | 1301 | 1639 |
