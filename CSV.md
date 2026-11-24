# CSV

CSV is the format for tables: item lists, levels, balance data that a designer edits in a spreadsheet. It fits a resource that has **one typed array of flat records**; one record is one row. It is built into the engine; the enum value is `ResourceTextSerializer.FORMAT_CSV`, options are a [`SerializerOptions`](Class-SerializerOptions) resource.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Plain data: parse and stringify](#plain-data-parse-and-stringify)<br>
3\. [Resources: serialize and deserialize](#resources-serialize-and-deserialize)<br>
4\. [The file that is written](#the-file-that-is-written)<br>
5\. [Options](#options)<br>
6\. [Platforms](#platforms)<br>
7\. [Limitations](#limitations)
<!-- /toc -->

## Quick start

The table resource is `class_name ItemTable extends Resource` with `@export var entries: Array[Item]`. Step by step: (1) check with `can_serialize()`, (2) save, (3) load **with the class name as type hint**, because a CSV file has no type marker.

**GDScript**
```gdscript
if ResourceTextSerializer.can_serialize(table, ResourceTextSerializer.FORMAT_CSV):
	ResourceSaver.save(table, "user://items.csv")
var loaded := ResourceLoader.load("user://items.csv", "ItemTable") as ItemTable

var text := CSV.serialize(table)
var copy := CSV.deserialize(text, &"ItemTable") as ItemTable
```

**C#**
```csharp
if (ResourceTextSerializer.CanSerialize(table, ResourceTextSerializer.Format.Csv))
    ResourceSaver.Save(table, "user://items.csv");
var loaded = ResourceLoader.Load<ItemTable>("user://items.csv", "ItemTable");

string text = Csv.Serialize(table);
var copy = (ItemTable)Csv.Deserialize(text, "ItemTable");
```

**C++ (GDExtension)**
```cpp
if (ResourceTextSerializer::get_singleton()->can_serialize(table, ResourceTextSerializer::FORMAT_CSV)) {
	ResourceSaver::get_singleton()->save(table, "user://items.csv");
}
Ref<ItemTable> loaded = ResourceLoader::get_singleton()->load("user://items.csv", "ItemTable");

String text = CSV::serialize(table);
Ref<ItemTable> copy = CSV::deserialize(text, "ItemTable");
```

## Plain data: parse and stringify

With `csv_headers` (the default) the first row names the columns and every other row becomes a `Dictionary`; without headers every row is a `PackedStringArray`. Cells always stay `String`s (`007` stays `"007"`); convert with `int()` or `float()`. Quoted cells may contain the delimiter, `""` and line breaks. `parse()` and `parse_string()` take the options because delimiter and header mode matter for reading.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.csv_delimiter = ";"
var rows := CSV.parse_string("name;level\nAnn;3\nBob;7\n", options)
print(rows[1]["level"]) # Prints 7

var text := CSV.stringify([{ "name": "Ann", "note": "a, b" }, { "name": "Bob" }])
# name,note
# Ann,"a, b"
# Bob,
```

**C#**
```csharp
var options = new SerializerOptions { CsvDelimiter = ";" };
var rows = Csv.ParseString("name;level\nAnn;3\nBob;7\n", options);
GD.Print(rows[1].AsGodotDictionary()["level"]); // Prints 7

var csv = new Csv();
if (csv.Parse("a,b\n1,\"open\n") != Error.Ok)
    GD.Print(csv.GetErrorMessage()); // Prints Line 2: the quoted cell is not closed.
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_csv_delimiter(";");
Array rows = CSV::parse_string("name;level\nAnn;3\nBob;7\n", options);
Dictionary bob = rows[1];
```

## Resources: serialize and deserialize

`CSV.serialize(table)` writes the one typed array of the resource, one row per element, one column per stored property. `CSV.deserialize(text, type_hint, options)` fills the array again; the hint is always needed. Use the same `csv_delimiter` and `csv_headers` for writing and reading.

## The file that is written

For an `ItemTable` with the entries `sword` and `potion`:

```csv
name,count,weight,rarity,offset,code
Sword,1,0.5,Epic,"0.5, -2.0",007
Potion,3,0.5,Common,"0.0, 0.0",
```

Enums are written by name, vectors as text in one quoted cell, an empty `String` as an empty cell.

## Options

| Option | Effect on CSV |
|---|---|
| `csv_delimiter` | one character, `","` by default; also used when reading (`";"` for spreadsheets in many locales) |
| `csv_headers` | `true` writes a header row with property names; `false` writes all stored columns in property order and reads by position |
| `sort_keys` | columns of `stringify()` in alphabetical order (resources keep the property order) |
| `enums_as_names` | `Epic` or `5` |

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.csv_delimiter = ";"
var text := CSV.serialize(table, options)
var copy := CSV.deserialize(text, &"ItemTable", options) as ItemTable
```

**C#**
```csharp
var options = new SerializerOptions { CsvDelimiter = ";" };
string text = Csv.Serialize(table, options);
var copy = (ItemTable)Csv.Deserialize(text, "ItemTable", options);
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_csv_delimiter(";");
String text = CSV::serialize(table, options);
Ref<ItemTable> copy = CSV::deserialize(text, "ItemTable", options);
```

## Platforms

| Platform | Works | Notes |
|---|---|---|
| Windows, Linux, macOS, Android, iOS | ✔ | |
| Web | ✔ | Files only in `user://` (IndexedDB) and the PCK. |

## Limitations

- Only one typed array of flat records (simple values per record); `can_serialize()` tells if a resource fits.
- No type marker (load with a type hint) and no comments; cells are always `String`s when read as plain data.

Overview of all formats: [Text Serialization](Text-Serialization). Classes: [CSV](Class-CSV), [ResourceTextSerializer](Class-ResourceTextSerializer), [SerializerOptions](Class-SerializerOptions).
Issue: #5 (also #73)
