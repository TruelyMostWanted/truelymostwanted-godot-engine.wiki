# CSV

**Inherits:** `RefCounted`

Reads and writes CSV tables as arrays, and list resources as CSV.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Method Descriptions](#method-descriptions)<br>
&emsp;4.1\. [deserialize](#deserialize)<br>
&emsp;4.2\. [get_data](#get_data)<br>
&emsp;4.3\. [get_error_line](#get_error_line)<br>
&emsp;4.4\. [get_error_message](#get_error_message)<br>
&emsp;4.5\. [parse](#parse)<br>
&emsp;4.6\. [parse_string](#parse_string)<br>
&emsp;4.7\. [serialize](#serialize)<br>
&emsp;4.8\. [stringify](#stringify)
<!-- /toc -->

## Description

`CSV` converts CSV text (RFC 4180) to an `Array` of rows and back, with the same API as `JSON` and [TOML](Class-TOML): [parse](#parse) (with error details), [parse_string](#parse_string) and [stringify](#stringify) for data, [serialize](#serialize) and [deserialize](#deserialize) for list resources. It is part of core; no module is needed. Unlike the other format classes, [parse](#parse) and [parse_string](#parse_string) take `options` as well, because the delimiter and the header mode matter for reading.

Cells that contain the delimiter, a double quote, a line break or leading or trailing spaces are written in double quotes, and a double quote inside is doubled (`""`). The delimiter comes from `SerializerOptions.csv_delimiter` (one character, for example `;` or a tab).

With `SerializerOptions.csv_headers` (the default), the first row names the columns and [parse](#parse) returns an `Array` of `Dictionary`, one per row, keyed by column name. Without it, every row is a `PackedStringArray`. Cells are always `String`s, there is no type guessing (`007` stays `"007"`).

In C# the class is called `Csv`.

**GDScript**
```gdscript
var csv := CSV.new()
if csv.parse("name,level\nAnn,3\n\"Bob, Jr.\",7\n") == OK:
	for row in csv.get_data():
		print(row["name"], ": ", row["level"]) # Prints Ann: 3, then Bob, Jr.: 7
else:
	print(csv.get_error_message())

print(CSV.stringify([{ "name": "Ann", "level": 3 }]))
# name,level
# Ann,3
```

**C#**
```csharp
var csv = new Csv();
if (csv.Parse("name,level\nAnn,3\n\"Bob, Jr.\",7\n") == Error.Ok)
{
    foreach (var row in csv.GetData())
        GD.Print(row.AsGodotDictionary()["name"], ": ", row.AsGodotDictionary()["level"]);
}
else
{
    GD.Print(csv.GetErrorMessage());
}

GD.Print(Csv.Stringify(new Godot.Collections.Array { new Godot.Collections.Dictionary { { "name", "Ann" }, { "level", 3 } } }));
```

**C++ (GDExtension)**
```cpp
Ref<CSV> csv;
csv.instantiate();
if (csv->parse("name,level\nAnn,3\n") == OK) {
	Array rows = csv->get_data();
	Dictionary first = rows[0];
	UtilityFunctions::print(first["level"]); // Prints 3
}
```

**Note:** The static methods can be called from any thread. A `CSV` instance should be used by one thread at a time.

## Tutorials

- [Guide: Text serialization, format classes](Text-Serialization#read-plain-data-with-the-format-classes)
- [Guide: Tables as CSV](Text-Serialization#store-a-table-as-csv)

## Methods

| Return | Signature |
|---|---|
| `Resource` | [deserialize](#deserialize)(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) static |
| `Array` | [get_data](#get_data)() const |
| `int` | [get_error_line](#get_error_line)() const |
| `String` | [get_error_message](#get_error_message)() const |
| `Error` | [parse](#parse)(text: `String`, options: `SerializerOptions` = `null`) |
| `Array` | [parse_string](#parse_string)(text: `String`, options: `SerializerOptions` = `null`) static |
| `String` | [serialize](#serialize)(resource: `Resource`, options: `SerializerOptions` = `null`) static |
| `String` | [stringify](#stringify)(data: `Array`, options: `SerializerOptions` = `null`) static |

## Method Descriptions

### deserialize

`Resource` **deserialize**(text: `String`, type_hint: `StringName` = `&""`, options: `SerializerOptions` = `null`) static

Creates a list `Resource` of the class `type_hint` from CSV `text`: every row becomes one element of its typed array of resources. CSV has no type marker, so `type_hint` is needed. Returns `null` and prints an error if the text can't be read. The same as `ResourceTextSerializer.deserialize(text, ResourceTextSerializer.FORMAT_CSV, type_hint, options)`.

**GDScript**
```gdscript
var table := CSV.deserialize(text, &"ItemTable") as ItemTable
```

**C#**
```csharp
var table = (ItemTable)Csv.Deserialize(text, "ItemTable");
```

**C++ (GDExtension)**
```cpp
Ref<Resource> table = CSV::deserialize(text, "ItemTable");
```

### get_data

`Array` **get_data**() const

Returns the rows read by the last successful call to [parse](#parse), or an empty `Array`.

### get_error_line

`int` **get_error_line**() const

Returns the line (starting at 1) of the error of the last call to [parse](#parse), or `0` if it succeeded. For a row with more cells than the header has columns, this is the row number, which differs from the line if a quoted cell above contains a line break.

### get_error_message

`String` **get_error_message**() const

Returns the error message of the last call to [parse](#parse), or an empty `String` if it succeeded. The message starts with the position, for example `Line 3: the quoted cell is not closed.` or `Row 2: 3 cells, but the header has 2 columns.`

### parse

`Error` **parse**(text: `String`, options: `SerializerOptions` = `null`)

Parses the CSV `text` with the delimiter and header mode of `options` (`null` uses the project settings). Returns `OK` and stores the rows for [get_data](#get_data), or `ERR_PARSE_ERROR` and stores the error for [get_error_line](#get_error_line) and [get_error_message](#get_error_message). Errors are a quoted cell that is not closed and, with headers, a row with more cells than the header has columns. Missing cells at the end of a row are empty strings. Empty lines are skipped.

### parse_string

`Array` **parse_string**(text: `String`, options: `SerializerOptions` = `null`) static

Parses the CSV `text` and returns its rows, like [parse](#parse). Returns an empty `Array` and prints the error if the text can't be read.

**GDScript**
```gdscript
var options := SerializerOptions.new()
options.csv_headers = false
options.csv_delimiter = ";"
var rows := CSV.parse_string("007;x\n1;2\n", options)
print(rows[0][0]) # Prints 007 (a String)
```

**C#**
```csharp
var rows = Csv.ParseString("007;x\n1;2\n", new SerializerOptions { CsvHeaders = false, CsvDelimiter = ";" });
GD.Print(((string[])rows[0])[0]); // Prints 007
```

**C++ (GDExtension)**
```cpp
Ref<SerializerOptions> options;
options.instantiate();
options->set_csv_headers(false);
options->set_csv_delimiter(";");
Array rows = CSV::parse_string("007;x\n1;2\n", options);
PackedStringArray first = rows[0];
```

### serialize

`String` **serialize**(resource: `Resource`, options: `SerializerOptions` = `null`) static

Returns a list `resource` as CSV text: the resource needs exactly one typed array of resources with simple properties, and every element becomes one row. Use `ResourceTextSerializer.can_serialize()` to check a resource first. Returns an empty `String` and prints an error if the resource can't be written. The same as `ResourceTextSerializer.serialize(resource, ResourceTextSerializer.FORMAT_CSV, options)`.

**GDScript**
```gdscript
if ResourceTextSerializer.can_serialize(table, ResourceTextSerializer.FORMAT_CSV):
	var text := CSV.serialize(table)
```

**C#**
```csharp
if (ResourceTextSerializer.CanSerialize(table, ResourceTextSerializer.Format.Csv))
{
    string text = Csv.Serialize(table);
}
```

**C++ (GDExtension)**
```cpp
String text = CSV::serialize(table);
```

### stringify

`String` **stringify**(data: `Array`, options: `SerializerOptions` = `null`) static

Writes the rows in `data` as CSV text. Rows are either all `Dictionary`s or all arrays (`Array` or `PackedStringArray`). For dictionaries, the columns are the keys in order of first appearance (sorted with `SerializerOptions.sort_keys`), a header row is written unless `SerializerOptions.csv_headers` is off, and a missing key is an empty cell. Values are converted with `str()`, `null` is an empty cell. Returns an empty `String` and prints an error if a row has another type.

**GDScript**
```gdscript
var text := CSV.stringify([{ "name": "Ann", "note": "a, \"b\"" }, { "name": "Bob", "level": 3 }])
# name,note,level
# Ann,"a, ""b""",
# Bob,,3
```

**C#**
```csharp
var tabs = new SerializerOptions { CsvHeaders = false, CsvDelimiter = "\t" };
string text = Csv.Stringify(new Godot.Collections.Array { new string[] { "a", "b c" }, new string[] { "1", "2" } }, tabs);
```

**C++ (GDExtension)**
```cpp
Array rows;
rows.push_back(PackedStringArray({ "a", "b c" }));
rows.push_back(PackedStringArray({ "1", "2" }));
String text = CSV::stringify(rows);
```
