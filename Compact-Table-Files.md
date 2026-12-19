# Compact table files

> **Status:** 🟡 Planned · Docs: [#1108](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1108) · Version: 0.4.0

Large tables become small [Apache Parquet](https://parquet.apache.org/) files that pandas and DuckDB read too, and one field of a large file loads alone. Related: [Binary Layout](Binary-Layout), [Data Tables](Data-Tables), [ParquetSerializer](Class-ParquetSerializer), [ParquetReader](Class-ParquetReader), [BinaryLayout](Class-BinaryLayout#planned-changes).

<!-- toc -->
**Contents**

1\. [Which format do I take?](#which-format-do-i-take)<br>
2\. [Where you see it](#where-you-see-it)<br>
3\. [Data model and files](#data-model-and-files)<br>
4\. [Use it](#use-it)<br>
&emsp;4.1\. [1. Save the log as Parquet](#1-save-the-log-as-parquet)<br>
&emsp;4.2\. [2. Load it](#2-load-it)<br>
&emsp;4.3\. [3. Draw a chart from one column](#3-draw-a-chart-from-one-column)<br>
&emsp;4.4\. [4. Read some columns of all records](#4-read-some-columns-of-all-records)<br>
&emsp;4.5\. [5. Open the file in pandas or DuckDB](#5-open-the-file-in-pandas-or-duckdb)<br>
&emsp;4.6\. [6. Write a log that does not fit into memory](#6-write-a-log-that-does-not-fit-into-memory)<br>
&emsp;4.7\. [7. Save in the background](#7-save-in-the-background)<br>
&emsp;4.8\. [8. Keep the binary file and read one field fast](#8-keep-the-binary-file-and-read-one-field-fast)<br>
&emsp;4.9\. [9. Use Parquet in the editor](#9-use-parquet-in-the-editor)<br>
&emsp;4.10\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.11\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## Which format do I take?

| I want | Format |
|---|---|
| a small file, or a file for other tools | Parquet |
| one field fast, with bytes I control | binary, field after field |
| whole records or single ones fast | binary, record after record |
| to change single cells | [SQLite](SQLite) |
| to edit by hand | [CSV](CSV), [JSON](JSON) |

The same log of 100,000 items with 9 fields, measured in [#917](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/917):

| File | Size |
|---|---|
| JSON | 17.03 MB |
| binary, both orders | 11.70 MB |
| CSV | 8.33 MB |
| Parquet | 1.58 MB |

## Where you see it

The Tables dock opens `.parquet` files. You can look, filter and sort, but not edit.

![Tables dock with a Parquet file](images/Compact-Table-Files/tables-dock-parquet.png)

## Data model and files

A game logs every item that drops. One record:

**GDScript**
```gdscript
class_name DroppedItem
extends Resource

@export var item_name: String
@export var level: int = 1
@export var price: int
```

**C#**
```csharp
[GlobalClass]
public partial class DroppedItem : Resource
{
    [Export] public string ItemName { get; set; }
    [Export] public int Level { get; set; } = 1;
    [Export] public int Price { get; set; }
}
```

The same three records in the two binary orders. Both files have the same size.

```text
Record after record:  Sword 3 10 | Bow 7 15 | Axe 1 12
Field after field:    Sword Bow Axe | 3 7 1 | 10 15 12
```

## Use it

### 1. Save the log as Parquet

**GDScript**
```gdscript
var drops: Array[DroppedItem] = []

func save_drops() -> void:
    ParquetSerializer.serialize_to_file("user://drops.parquet", drops)
```

**C#**
```csharp
private Godot.Collections.Array<DroppedItem> _drops = new();

private void SaveDrops()
{
    ParquetSerializer.SerializeToFile(path: "user://drops.parquet", value: Variant.From(from: _drops));
}
```

The file knows its names and types, so there is no layout to keep. A `DataTable` works the same way: pass the table instead of the list.

### 2. Load it

**GDScript**
```gdscript
func load_drops() -> void:
    if ParquetDeserializer.deserialize_from_file_into("user://drops.parquet", drops) != OK:
        print("The log could not be read, the list stays as it was.")
```

**C#**
```csharp
private void LoadDrops()
{
    Error error = ParquetDeserializer.DeserializeFromFileInto(path: "user://drops.parquet", target: Variant.From(from: _drops));
    if (error != Error.Ok)
    {
        GD.Print("The log could not be read, the list stays as it was.");
    }
}
```

A value that is missing in the file keeps the default of the class: here `level` is 1.

### 3. Draw a chart from one column

The names and prices are not read.

**GDScript**
```gdscript
func show_levels() -> void:
    var reader := ParquetReader.open("user://drops.parquet")
    if not reader.is_open():
        $Message.text = reader.get_result().get_error_message()
        return
    var missing := reader.get_missing_records("level")
    $Message.text = "%d drops, %d without a level" % [reader.get_record_count(), missing.size()]
    var levels: PackedInt64Array = reader.read_column_values("level")
    for index in missing:
        levels[index] = -1 # so that it is not counted as level 0
    draw_chart(levels)
```

**C#**
```csharp
private void ShowLevels()
{
    var reader = ParquetReader.Open(path: "user://drops.parquet");
    var message = GetNode<Label>(path: "Message");
    if (!reader.IsOpen())
    {
        message.Text = reader.GetResult().GetErrorMessage();
        return;
    }
    long[] missing = reader.GetMissingRecords(column: "level");
    message.Text = $"{reader.GetRecordCount()} drops, {missing.Length} without a level";
    long[] levels = reader.ReadColumnValues(column: "level").AsInt64Array();
    foreach (long index in missing)
    {
        levels[index] = -1; // so that it is not counted as level 0
    }
    DrawChart(levels: levels);
}
```

![A chart of item levels in a game](images/Compact-Table-Files/game-level-chart.png)

### 4. Read some columns of all records

**GDScript**
```gdscript
var options := ParquetOptions.new()
options.columns = ["item_name", "price"]
ParquetDeserializer.deserialize_from_file_into("user://drops.parquet", drops, options)
```

**C#**
```csharp
var options = new ParquetOptions { Columns = ["item_name", "price"] };
ParquetDeserializer.DeserializeFromFileInto(path: "user://drops.parquet", target: Variant.From(from: _drops), options: options);
```

### 5. Open the file in pandas or DuckDB

```python
import pandas
drops = pandas.read_parquet("drops.parquet")
drops[drops.price > 50].to_parquet("expensive.parquet")
```

```sql
SELECT item_name, count(*) FROM 'drops.parquet' GROUP BY item_name;
```

`expensive.parquet` opens in the game like your own file. Without a class you get one `Dictionary` per record. A date of pandas is text, and a missing value is not in the `Dictionary`:

**GDScript**
```gdscript
var rows: Array = ParquetDeserializer.deserialize_from_file("user://expensive.parquet")
for row in rows:
    if row.has("found_at"):
        print(row["item_name"], " ", DateTime.from_text(row["found_at"]))
```

**C#**
```csharp
var rows = ParquetDeserializer.DeserializeFromFile(path: "user://expensive.parquet").AsGodotArray<Godot.Collections.Dictionary>();
foreach (var row in rows)
{
    if (row.ContainsKey(key: "found_at"))
    {
        GD.Print(row["item_name"], " ", Godot.DateTime.Parse(text: row["found_at"].AsString()));
    }
}
```

An old tool that does not know zstd needs `options.compression = ParquetOptions.COMPRESSION_GZIP` when you write.

### 6. Write a log that does not fit into memory

The writer keeps one group of 65,536 records in memory. Name the columns first, so every record may leave some out.

**GDScript**
```gdscript
var writer: ParquetWriter

func start_log() -> void:
    var options := ParquetOptions.new()
    options.layout = DataLayout.create_from_class(DroppedItem)
    writer = ParquetWriter.open("user://drops.parquet", options)

func log_drop(item: DroppedItem) -> void:
    writer.write_record({ "item_name": item.item_name, "level": item.level, "price": item.price })

func end_log() -> void:
    if writer.close() != OK: # only now the file is there
        print(writer.get_result().get_error_message())
```

**C#**
```csharp
private ParquetWriter _writer;

private void StartLog()
{
    var options = new ParquetOptions { Layout = DataLayout.CreateFromClass(type: "DroppedItem") };
    _writer = ParquetWriter.Open(path: "user://drops.parquet", options: options);
}

private void LogDrop(DroppedItem item)
{
    _writer.WriteRecord(record: new Godot.Collections.Dictionary { { "item_name", item.ItemName }, { "level", item.Level }, { "price", item.Price } });
}

private void EndLog()
{
    if (_writer.Close() != Error.Ok) // only now the file is there
    {
        GD.Print(_writer.GetResult().GetErrorMessage());
    }
}
```

You cannot add to a finished file. Write one file per match or day.

### 7. Save in the background

**GDScript**
```gdscript
var request := ParquetSerializer.request_serialize_to_file("user://drops.parquet", drops)
request.changed.connect(func(): $Bar.value = request.get_ratio())
request.failed.connect(func(_error): print(request.get_result().get_error_message()))
```

**C#**
```csharp
var request = ParquetSerializer.RequestSerializeToFile(path: "user://drops.parquet", value: Variant.From(from: _drops));
request.Changed += () => GetNode<ProgressBar>(path: "Bar").Value = request.GetRatio();
request.Failed += error => GD.Print(request.GetResult().GetErrorMessage());
```

`request.cancel()` stops it, and the old file stays. Loading has `request_deserialize_from_file_into()`. More in [Load and save large data files in the background](Background-Data-Files).

### 8. Keep the binary file and read one field fast

**GDScript**
```gdscript
var layout := BinaryLayout.create_from_class(DroppedItem)
layout.order = BinaryLayout.ORDER_FIELDS
BinaryRecordSerializer.serialize_to_file("user://drops.bin", drops, layout)

var reader := BinaryRecordReader.open("user://drops.bin", layout)
var levels: PackedInt64Array = reader.read_field_values("level")
reader.seek_record(1)
var bow = reader.read_record() # works in both orders
```

**C#**
```csharp
var layout = BinaryLayout.CreateFromClass(type: "DroppedItem");
layout.Order = BinaryLayout.StorageOrder.Fields;
BinaryRecordSerializer.SerializeToFile(path: "user://drops.bin", value: Variant.From(from: _drops), layout: layout);

var reader = BinaryRecordReader.Open(path: "user://drops.bin", layout: layout);
long[] levels = reader.ReadFieldValues(field: "level").AsInt64Array();
reader.SeekRecord(index: 1);
var bow = reader.ReadRecord(); // works in both orders
```

You can also set **Order** in the inspector of a saved layout.

![Order in the inspector](images/Compact-Table-Files/inspector-order.png)

**Keep layout and file together.** The file does not say which order it has. With the wrong order you get wrong values, often without an error. To change the order, read the file with the old layout and write it with the new one.

### 9. Use Parquet in the editor

- **Serialize As > Parquet** writes a list from the inspector into a file.
- **Deserialize From** reads it back and shows first which columns fit your variables.
- Click a `.parquet` file in the FileSystem dock: the Tables dock shows it, without any setup.

![Serialize As Parquet](images/Compact-Table-Files/serialize-as-parquet.png)

### When something goes wrong

| What you see | What to do |
|---|---|
| `"effects" is a list of objects` | Leave the variable out with `mapping.selection`, or use JSON or SQLite. |
| `column "tags" holds nested values` | Name the other columns in `ParquetOptions.columns`. |
| `column "price" uses the compression LZ4` | The same, or save the file in pandas with `compression="zstd"`. |
| `the end of the file is missing` | The file was copied only in part, or it is no Parquet file. |
| `record 70000 has a new column` | Name all columns in `ParquetOptions.layout`, see step 6. |
| `a block of ... records takes 117 MiB` | Lower `records_per_block` of the layout. |

### C++ (GDExtension)

<!-- chapter 3: C++ example -->

## Example

<!-- chapter 3: link to the folder of the test project -->

## Further

- All platforms and web. Write to `user://`: in an exported game `res://` is read-only. Files in `res://` are exported with the game.
- Web: the `request_` calls work in small steps on the main thread.
- Parquet holds one flat table. `Color`, `Vector2` and lists of simple values are stored as text.
- Classes: [ParquetOptions](Class-ParquetOptions), [ParquetSerializer](Class-ParquetSerializer), [ParquetDeserializer](Class-ParquetDeserializer), [ParquetWriter](Class-ParquetWriter), [ParquetReader](Class-ParquetReader), [BinaryLayout](Class-BinaryLayout#planned-changes), [BinaryRecordReader](Class-BinaryRecordReader#planned-changes), [DataTableReader](Class-DataTableReader#planned-changes)
- Issue: [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

## Measurements

<!-- chapter 3: Expected | Measured of the concept -->
