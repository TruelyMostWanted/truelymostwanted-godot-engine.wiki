# CSV

CSV is the format for tables: item lists, level data and balance values that a designer edits in a spreadsheet. The class `CSV` reads and writes rows as plain data, and saves a table resource (one typed array of records) as a `.csv` file with one row per record.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Save a table resource as CSV](#save-a-table-resource-as-csv)<br>
3\. [Read rows from a spreadsheet](#read-rows-from-a-spreadsheet)<br>
4\. [Write rows](#write-rows)<br>
5\. [Use a semicolon as delimiter](#use-a-semicolon-as-delimiter)<br>
6\. [Data CSVs in the project](#data-csvs-in-the-project)<br>
7\. [Reference](#reference)<br>
8\. [Platforms](#platforms)<br>
9\. [Limitations](#limitations)
<!-- /toc -->

## How it works

A resource fits CSV when it has exactly one typed array of flat records, for example `@export var entries: Array[Item]`. Every record becomes a row, every stored property a column. A CSV file has no room for a type marker, so you always load it with the class name as type hint. As plain data, the first row names the columns and every other row is a `Dictionary` of `String`s. In C#, the class is called `Csv`.

Full API: [CSV](Class-CSV), [SerializerOptions](Class-SerializerOptions), [ResourceTextSerializer](Class-ResourceTextSerializer). All formats: [Text Serialization](Text-Serialization).

## Save a table resource as CSV

`can_serialize()` tells you whether a resource fits.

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
{
    ResourceSaver.Save(table, "user://items.csv");
}
var loaded = ResourceLoader.Load<ItemTable>("user://items.csv", "ItemTable");
```

**C++ (GDExtension)**
```cpp
if (ResourceTextSerializer::get_singleton()->can_serialize(table, ResourceTextSerializer::FORMAT_CSV)) {
	ResourceSaver::get_singleton()->save(table, "user://items.csv");
}
Ref<ItemTable> loaded = ResourceLoader::get_singleton()->load("user://items.csv", "ItemTable");
```

`user://items.csv` with a sword and a potion (the `Item` class is shown in [Text Serialization](Text-Serialization#compare-the-output-of-the-formats)):

```csv
name,count,weight,rarity,offset,code
Sword,1,0.5,Epic,"0.5, -2.0",007
Potion,3,0.5,Common,"0.0, 0.0",
```

Enums are written by name, vectors as one quoted cell. `CSV.serialize(table)` and `CSV.deserialize(text, "ItemTable")` do the same with strings.

## Read rows from a spreadsheet

`parse_string()` returns an `Array` of rows. Cells stay `String`s (`007` stays `"007"`); convert them with `int()` or `float()`. Quoted cells may contain the delimiter, `""` and line breaks.

**GDScript**
```gdscript
var rows := CSV.parse_string("name,level\nAnn,3\nBob,7\n")
for row in rows:
	print(row["name"], " ", int(row["level"]))
```

**C#**
```csharp
var rows = Csv.ParseString("name,level\nAnn,3\nBob,7\n");
foreach (var row in rows)
{
    var cells = row.AsGodotDictionary();
    GD.Print(cells["name"], " ", cells["level"].AsString().ToInt());
}
```

**C++ (GDExtension)**
```cpp
Array rows = CSV::parse_string("name,level\nAnn,3\nBob,7\n");
for (int i = 0; i < rows.size(); i++) {
	Dictionary row = rows[i];
	UtilityFunctions::print(row["name"], " ", String(row["level"]).to_int());
}
```

Use a `CSV` instance to get the error: for `a,b\n1,"open`, `get_error_message()` returns `Line 2: the quoted cell is not closed.` With `csv_headers = false`, every row is a `PackedStringArray` and the first row is data.

## Write rows

`stringify()` takes the rows as dictionaries. The columns are the keys of all rows; a missing key is an empty cell.

**GDScript**
```gdscript
print(CSV.stringify([{ "name": "Ann", "note": "a, b" }, { "name": "Bob" }]))
```

**C#**
```csharp
var rows = new Godot.Collections.Array
{
    new Godot.Collections.Dictionary { { "name", "Ann" }, { "note", "a, b" } },
    new Godot.Collections.Dictionary { { "name", "Bob" } },
};
GD.Print(Csv.Stringify(rows));
```

**C++ (GDExtension)**
```cpp
Dictionary ann;
ann["name"] = "Ann";
ann["note"] = "a, b";
Dictionary bob;
bob["name"] = "Bob";
Array rows;
rows.push_back(ann);
rows.push_back(bob);
UtilityFunctions::print(CSV::stringify(rows));
```

Output:

```csv
name,note
Ann,"a, b"
Bob,
```

## Use a semicolon as delimiter

Spreadsheets in many locales save CSV with `;`. Pass the same options for writing and reading.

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

Output:

```csv
name;count;weight;rarity;offset;code
Sword;1;0.5;Epic;0.5, -2.0;007
Potion;3;0.5;Common;0.0, 0.0;
```

## Data CSVs in the project

The editor imports every `.csv` in `res://` as a translation by default ("CSV Translation" in the Import dock). The importer checks the header row: a column is a locale when it starts with a known language code (`en`, `de`, `pt_BR`, ...).

- **No column is a locale** (`name,health,speed`): nothing is imported. One warning names the file and its columns. Before #281 every column became a bogus translation such as `units.health.translation`.
- **Some columns are not locales** in a translation table: an invalid header cell (for example an empty one) is reported in one error per file, a column with an unknown language code (`comment`) in one warning per file. Unknown codes are still imported, so custom locales keep working. Prefix a column with `_` (`_comment`) to ignore it.

For data files, select the CSV in the FileSystem dock, choose **Keep File (exported as is)** as import mode in the Import dock and click **Reimport**. The file then ships unchanged in the PCK, and `CSV.parse_string(FileAccess.get_file_as_string(path))` reads it at runtime.

In the editor, a CSV file opens in the text editor and in the **CSV Table** bottom dock at the same time (see [`CSV`](Class-CSV)). A [DataSchema](Class-DataSchema) listed in the project setting `filesystem/data/schema_files` types and checks the cells: invalid rows are marked in both editors while you type.

![CSV Table dock with a cell that fails the schema](images/CSV/csv-table-dock.png)

![A CSV file in the text editor with live schema errors](images/CSV/data-file-schema-errors.png)

## Reference

| Call | Does |
|---|---|
| `serialize(resource, options)` | Resource to text. |
| `deserialize(text, type_hint, options)` | Text to resource; `type_hint` names the class if there is no `$type`. |
| `parse_string(text, options)` | Static: text to `Array` of rows. |
| `stringify(data, options)` | Static: `Array` of rows to text. |
| `parse(text, options)` | Instance: returns `OK` or an error; then `get_data()`, `get_error_line()`, `get_error_message()`. |

`options` is a [SerializerOptions](Class-SerializerOptions); `null` uses the project settings under `filesystem/resources/text_formats/`.

## Platforms

All platforms. On the Web, files can be written only to `user://` (IndexedDB); `res://` files come from the PCK.

## Limitations

- Only one typed array of flat records; nested resources and dictionaries inside a record don't fit.
- No type marker (always load with a type hint) and no comments.

Issues: #5, #73, #281
