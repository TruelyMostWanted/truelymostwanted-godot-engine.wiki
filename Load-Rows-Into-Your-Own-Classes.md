# Load rows into your own classes

Load the rows of a table file (CSV, TSV, JSON, INI, XML, YAML, TOML, `.gdtable`, SQLite) straight into objects of a class you write yourself, in GDScript, C# or C++. Your class is the schema: its members are the columns. The `Item` used below is only an example (#471); the engine has no item class.

- C#: `DataTableRows<T>` with a source generator (this page, below).
- GDScript and C++: `DataTable.load_array()` into a typed `Array[T]` (section follows with #590).
- Why not a `Dictionary` per row: measured in #588, see `## Measurements`.

<!-- toc -->
**Contents**

1\. [C#: DataTableRows<T>](#c-datatablerowst)<br>
&emsp;1.1\. [Mark the class](#mark-the-class)<br>
&emsp;1.2\. [Load and save](#load-and-save)<br>
&emsp;1.3\. [Pages and keys](#pages-and-keys)<br>
&emsp;1.4\. [GDScript and C++](#gdscript-and-c)<br>
&emsp;1.5\. [Platforms](#platforms)<br>
2\. [Measurements](#measurements)
<!-- /toc -->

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
List<Item> items = DataTableRows<Item>.LoadAll("user://items.csv");
Item[] array = DataTableRows<Item>.LoadArray("user://items.json");
DataTableRows<Item>.SaveAll(items, "user://items.yaml");
```
- `LoadAll()` and `LoadArray()` return `null` if the file does not read.
- An enum is read by member name (ignoring case) or number and written as its name.
- A column the file lacks keeps the value of the constructor. A file column without a member is ignored. An absent cell, or a cell that does not convert to the member type, gives the default of the type (not the constructor value).
- The file column is converted to the member type in place; a cell that does not convert (text in an integer column, a float with a fraction in an integer column) gives the default of the type. `rows.Warnings` lists the columns with such cells (one entry per column); `LoadAll()` prints them as warnings.
- `SaveAll()` builds one dictionary per row, in chunks of 1024.

### Pages and keys
```csharp
using DataTableRows<Item> rows = DataTableRows<Item>.Open("user://items.json");
List<Item> page = rows.ReadPage(100);
Item sword = rows.GetByKey(12);
```
- `RowCount`, `Position` (clamped to 0 to `RowCount`) and `IsEof` follow `ReadPage()`.
- `GetByKey()` throws `InvalidOperationException` if the class has no `KeyColumn`, and `ObjectDisposedException` after `Dispose()`.
- The engine reads the whole file into typed columns once; each column comes over in one call, `T` is built from them in C#. `Open()` does not stream: the file is in memory until `Dispose()`.

### GDScript and C++
`DataTableRows<T>` is C# only. GDScript and GDExtension use `DataTable.load_array()` and `DataTable.save_array()` with a typed array of the class.

### Platforms
Windows, Linux, macOS, Android, iOS and Web: the same code path; the generator replaces reflection.

## Measurements

See #588 (100,000 CSV rows of a user `Item` class): building objects on the C# side from typed columns 232 ms against 366 ms for one call per cell and 1,639 ms for a `Dictionary` per row.

Not measured yet (#588).
