# Load rows into your own classes

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#586](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/586)

Load the rows of a table file (CSV, TSV, JSON, INI, XML, YAML, TOML, `.gdtable`, SQLite) straight into objects of a class you write yourself, in GDScript, C# or C++. Your class is the layout: its members are the columns. The `Item` used below is only an example; the engine has no item class.

- GDScript and C++: the deserializer of the format (`CSVDeserializer.deserialize_from_file_into()`) fills a typed `Array[T]`.
- C#: `DataTableRows<T>` with a source generator (below).
- Why not a `Dictionary` per row: measured, see `## Measurements`.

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

- `CSVDeserializer.deserialize_from_file_into(path, target)` fills an `Array[Item]`: one object per row, no `DataTable` and no `Dictionary` in between. The other formats have the same method: `JSONDeserializer`, `INIDeserializer`, `XMLDeserializer`, `YAMLDeserializer`, `TOMLDeserializer`.
- A column is matched to a property of the class by name (`@export`) in any name case. A column without a property is ignored; a property without a column keeps its default.
- The deserializer reads an enum property from the member name in any spelling (`WEAPON`, `Weapon`, `two handed`) or from its number. `DataTableReader` reads the number only: a name in a CSV cell is not converted there and the property keeps its default.
- `try_deserialize_from_file_into()` returns a [DataResult](Class-DataResult) instead of printing: its warnings list cells that do not convert.
- To write the objects back, use the serializer of a format: `JSONSerializer.serialize_to_file(path, items)`.

```gdscript
class_name ShopItem extends Resource
enum ItemType { WEAPON, ARMOR, POTION }
@export var id: int
@export var item_name: String
@export var item_type: ItemType
@export var weight: float

var items: Array[ShopItem] = []
var result := CSVDeserializer.try_deserialize_from_file_into("res://items.csv", items)
if not result.is_ok():
	print(result.get_error_message())
for warning in result.get_warnings():
	print(warning)
JSONSerializer.serialize_to_file("user://items_saved.json", items)
```

To validate the keys of the loaded objects, make a table of them: `DataTable.create_from_array(items).validate()` returns a `DataResult` (see [Data tables](Data-Tables#find-sort-and-validate)).

Find a loaded object by its key with `DataTableArrayIndex` (built on the first lookup, rebuilt after a change; a key set to a new value is found after `rebuild()`):

```gdscript
var index := DataTableArrayIndex.create(items, &"id")
var sword: ShopItem = index.get_by_key(1001)
print(index.has_key(9999))
```

Read rows without an object per row: `read_each_into` fills one reused object and calls your callback for each row. **Do not keep the object**; copy what you need. Return `true` from the callback to stop. An absent cell gets back the value the property had before the first row. The layout of the class types the cells of a text file:

```gdscript
var reader := DataTableReader.new()
reader.open("res://items.csv", DataLayout.create_from_class(ShopItem))
var row := ShopItem.new()
var totals := [0.0] # A lambda changes the content of an array, not a local number.
reader.read_each_into(row, func(item: ShopItem) -> bool:
	totals[0] += item.weight
	return false)
```

For tools in C# and for large files, `read_columns(count)` returns one typed packed array per column and page, `get_absent_cells(column)` the absent bitmap (valid until the next `read_columns`), and `DataTable.set_column_values(column, values, absent)` saves a column without a `Dictionary` per row.

### C++ (module or GDExtension)

```cpp
Array items;
items.set_typed(Variant::OBJECT, StringName("Item"), Variant()); // a native class by name; a script class by its Script
Ref<DataResult> result = CSVDeserializer::try_deserialize_from_file_into("res://items.csv", items);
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

In a GDExtension (godot-cpp), the same call reads into a typed array of your own native class:

```cpp
Array ShopItemNative::load_rows(const String &p_path) {
	Array rows = Array(Array(), Variant::OBJECT, StringName("ShopItemNative"), Variant());
	Error error = CSVDeserializer::deserialize_from_file_into(p_path, rows);
	ERR_FAIL_COND_V_MSG(error != OK, Array(), "deserialize_from_file_into failed.");
	return rows;
}
```

godot-cpp has no 4.8 branch yet: build against `master` with the API dumped from this engine (`--dump-extension-api`).

![Editor Output panel: three ShopItem objects loaded, a DataTableArrayIndex lookup for Sword, has_key false, total weight 15.7](images/Load-Rows-Into-Your-Own-Classes/rows-into-shop-items.png)

### Hot reload

When a GDScript class gets a new property, the next `deserialize_from_file_into()` fills it. Free the old rows first: a script cannot reload while instances exist.

## C#: DataTableRows<T>

Load a data file into objects of your own C# class and save them back. It works on a `DataTable`: make one of your objects with `ToTable()`, or load a table from a `.gdtable` file or a deserializer. No reflection and no delegates: a source generator writes the column code, so it is safe for AOT and iOS.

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
var items = new List<Item> { new Item { Id = 1, Name = "Iron Sword" }, new Item { Id = 2, Name = "Elixir" } };
DataTable table = DataTableRows.ToTable(items);            // the objects as a table
CsvSerializer.SerializeToFile("user://items.csv", table);  // the table as a file
using DataTableRows<Item> rows = DataTableRows.Open<Item>(table); // the table as objects
```
- `Open<T>(table)` and `ToTable<T>(items)` are static methods of the non-generic `DataTableRows` class; `Open<T>()` returns a `DataTableRows<T>`.
- To read a file, make the table first: `DataTable.CreateFromRecords()` of the records of a deserializer, or `GD.Load<DataTable>("user://items.gdtable")`.
- An enum is read by member name (ignoring case) or number and written as its name.
- A column the table lacks keeps the value of the constructor. A table column without a member is ignored. An absent cell, or a cell that does not convert to the member type, gives the default of the type (not the constructor value).
- The table column is converted to the member type in place; a cell that does not convert (text in an integer column, a float with a fraction in an integer column) gives the default of the type. `rows.Warnings` lists the columns with such cells (one entry per column).
- `ToTable()` builds one dictionary per row, in chunks of 1024.
- Column names: the table of `ToTable()` has the names of the members; `DataTable.CreateFromArray()` names columns in snake_case, and `FillArray()`, `ReadObject()` and `DataTableRows<T>` match columns in any name case.

### Pages and keys
```csharp
using DataTableRows<Item> rows = DataTableRows.Open<Item>(table);
List<Item> page = rows.ReadPage(100);
Item sword = rows.GetByKey(12);
```
- `RowCount`, `Position` (clamped to 0 to `RowCount`) and `IsEof` follow `ReadPage()`.
- `GetByKey()` throws `InvalidOperationException` if the class has no `KeyColumn`, and `ObjectDisposedException` after `Dispose()`.
- The engine hands over each typed column in one call, `T` is built from them in C#. `Open()` does not stream: the table is in memory until `Dispose()`.

### Platforms
Windows, Linux, macOS, Android, iOS and Web: the same code path; the generator replaces reflection.

## Measurements

#588, CSV 100,000 rows, 10-field `Item` class. Expected values were written before measuring. Machine: Ryzen 9 9900X, Windows 11, editor release build with Mono, for both GDScript and C# rows. These numbers come from 0.3.2. They were not measured again for 0.3.3.

GDScript: median of 5 runs after one warm-up.

| Case | Expected ms | Measured ms |
|---|---|---|
| `read_row()` + `item.set(key, value)` loop | 600.5 | 680.9 |
| `CSVReader.read_records()` + GDScript set loop | 550.4 | 800.2 |
| Array load of 0.3.2 (`DataTable.load_array()`, removed) | 400.6 | 315.3 |
| `CSVDeserializer.deserialize_from_file_into()` | not recorded | not measured |
| Flyweight (`read_each_into()`, one reused object) | 140.4 | 91.2 |
| Parse only (no objects) | 35.2 | 57.4 |

The flyweight is 7.5x faster than the `read_row()` loop.

C#: building objects on the C# side from typed columns (`DataTableRows<T>`) took 232 ms, against 366 ms for one call per cell and 1,639 ms for a `Dictionary` per row. No expected values were recorded for these cases.

| Case | Expected ms | Measured ms |
|---|---|---|
| `DataTableRows<T>`: objects from typed columns | 351 | 232 |
| One call per cell | 1051 | 366 |
| `Dictionary` per row | 1301 | 1639 |
