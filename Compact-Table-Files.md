# Compact table files

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

Large tables become small [Apache Parquet](https://parquet.apache.org/) files, one field of a large file loads alone, and you change single values without a script or without writing the file again. Related: [Binary Layout](Binary-Layout), [Data Tables](Data-Tables), [ParquetSerializer](Class-ParquetSerializer), [ParquetReader](Class-ParquetReader), [BinaryLayout](Class-BinaryLayout#planned-changes).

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
&emsp;4.5\. [5. Change a Parquet file in the editor](#5-change-a-parquet-file-in-the-editor)<br>
&emsp;4.6\. [6. Write a log that does not fit into memory](#6-write-a-log-that-does-not-fit-into-memory)<br>
&emsp;4.7\. [7. Save in the background](#7-save-in-the-background)<br>
&emsp;4.8\. [8. Keep the binary file and read one field fast](#8-keep-the-binary-file-and-read-one-field-fast)<br>
&emsp;4.9\. [9. Overwrite one value of a binary file](#9-overwrite-one-value-of-a-binary-file)<br>
&emsp;4.10\. [10. Write and read Parquet in the editor](#10-write-and-read-parquet-in-the-editor)<br>
&emsp;4.11\. [When something goes wrong](#when-something-goes-wrong)<br>
&emsp;4.12\. [C++ (GDExtension)](#c-gdextension)<br>
5\. [Example](#example)<br>
6\. [Further](#further)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## Which format do I take?

| I want | Format |
|---|---|
| a small file that knows its columns and types | Parquet |
| one field fast, with bytes I control | binary, field after field |
| whole records or single ones fast | binary, record after record |
| to overwrite one number while the game runs | binary, both orders |
| to add, remove and change records while the game runs | [SQLite](SQLite) |
| to change a table in the editor | Parquet, SQLite, CSV, JSON |
| to edit by hand | [CSV](CSV), [JSON](JSON) |

The same log of 100,000 items with 9 fields, measured in [#917](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/917):

| File | Size |
|---|---|
| JSON | 17.03 MB |
| binary, both orders | 11.70 MB |
| CSV | 8.33 MB |
| Parquet | 1.58 MB |

## Where you see it

The Tables dock opens `.parquet` files. You can look, filter and sort, and change the file with **Edit Mode**, see [step 5](#5-change-a-parquet-file-in-the-editor).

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

The file knows its names and types, so there is no layout to keep. A `DataTable` works the same way: pass the table instead of the list. The file is packed with zstd; `compression` of [ParquetOptions](Class-ParquetOptions#compression) also offers gzip or none.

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

### 5. Change a Parquet file in the editor

A price in the log is wrong, or you want a new column.

1. Click `drops.parquet` in the FileSystem dock. The Tables dock shows it in pages.
2. Press **Edit Mode**.
3. Change cells. Add, duplicate or delete rows. Right-click a column title to rename the column, delete it or give it another type. **+ Column** adds one.
4. Ctrl+Z takes a step back, also on another page.
5. Press Ctrl+S.

![Edit Mode of a Parquet file](images/Compact-Table-Files/tables-dock-parquet-edit.png)

- **Nothing is written before you save.** The dock keeps your changes of all pages. Changed cells are yellow, new rows green.
- **Save writes the whole file again**, first as `drops.parquet.tmp`. If it fails or you cancel it, the old file and your changes are still there. The disk needs room for both files.
- **Memory:** saving holds one group of records (65,536 by default) and your changes, never the whole file.
- **Group size:** the file remembers how many records one group holds, and Save keeps that number. A file that does not say it gets groups of at least 65,536 records, or as large as its largest group if it has several.
- **Another type for a column:** the dock first counts the values that do not fit and asks. If you go on, they become empty.
- **An empty cell** is a missing value, not 0.
- After a save, undo starts anew.
- **View only:** if the engine cannot read one column, a banner names it and Edit Mode stays off. Saving would lose that column.

### 6. Write a log that does not fit into memory

The writer keeps one group of 65,536 records in memory. Name the columns first, so every record may leave some out.

The file remembers this number, so the Tables dock saves it again with the same group size. Set another one with `ParquetOptions.records_per_group`.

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
while request.is_running():
    await get_tree().process_frame
# The functions above hold the request, and the request holds them: without this it stays in memory.
for connection in request.changed.get_connections() + request.failed.get_connections():
    connection.signal.disconnect(connection.callable)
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

### 9. Overwrite one value of a binary file

The bow costs 20 now. Every field has a fixed size, so the game writes only the bytes of this price.

**GDScript**
```gdscript
func set_price(layout: BinaryLayout, index: int, price: int) -> void:
    var writer := BinaryRecordWriter.open_existing("user://drops.bin", layout)
    if writer.overwrite_value(index, "price", price) != OK:
        print("The price stays as it was.")
    writer.close()
```

**C#**
```csharp
private void SetPrice(BinaryLayout layout, int index, int price)
{
    var writer = BinaryRecordWriter.OpenExisting(path: "user://drops.bin", layout: layout);
    if (writer.OverwriteValue(index: index, field: "price", value: price) != Error.Ok)
    {
        GD.Print("The price stays as it was.");
    }
    writer.Close();
}
```

- Records count from 0, so the bow in the list above is record 1.
- A value of the wrong type, a text that is too long or a record that is not there gives an error, and no byte changes.
- There is no temp file. If the game crashes in this moment, this one value can be wrong, all others stay. For a save that must be whole, use `BinaryRecordSerializer`.
- New or removed records need a new file.

### 10. Write and read Parquet in the editor

- **Serialize As > Parquet** writes a list from the inspector into a file.
- **Deserialize From** reads it back and shows first which columns fit your variables.
- **Settings...** in Serialize As opens the Settings window that all formats share. For Parquet it holds **Compression** and **Records Per Group**, and below them the group **Mapping**, where you leave a variable out. The picture shows the two settings inside the dialog.
- **Replace** or **Append** in Deserialize From, as for every format. Replace is selected each time the dialog opens: the value in the inspector becomes the content of the file. Append adds to what is there, and is not remembered. Ctrl+Z takes the whole load back in one step.

![Serialize As Parquet](images/Compact-Table-Files/serialize-as-parquet.png)

### When something goes wrong

| What you see | What to do |
|---|---|
| `"effects" is a list of objects` | Leave the variable out with `mapping.selection`, or use JSON or SQLite. |
| `column "tags" holds nested values` | Name the other columns in `ParquetOptions.columns`. |
| `column "price" uses the compression LZ4` | The same. The engine reads none, zstd and gzip. |
| A banner in the Tables dock, Edit Mode is off | One column cannot be read. You can look at the others. |
| `drops.parquet changed on disk` when you save | The file was written elsewhere. Undo your changes to read it again. |
| `"item_name" in record 1: the text has 40 bytes, the field has 32` | Use a shorter text, or a larger field and a new file. |
| `The file has 1003 bytes, records of 48 bytes do not fit` | It is the wrong layout, or the file is cut. Nothing was overwritten. |
| `the end of the file is missing` | The file was copied only in part, or it is no Parquet file. |
| `record 70000 has a new column` | Name all columns in `ParquetOptions.layout`, see step 6. |
| `a block of ... records takes 117 MiB` | Lower `records_per_block` of the layout. |

### C++ (GDExtension)

<!-- chapter 3: C++ example -->

## Example

<!-- chapter 3: link to the folder of the test project -->

## Further

- All platforms and web. Write to `user://`: in an exported game `res://` is read-only, also for a single value. Files in `res://` are exported with the game.
- Web: the `request_` calls work in small steps on the main thread.
- Parquet holds one flat table. `Color`, `Vector2` and lists of simple values are stored as text.
- Classes: [ParquetOptions](Class-ParquetOptions), [ParquetSerializer](Class-ParquetSerializer), [ParquetDeserializer](Class-ParquetDeserializer), [ParquetWriter](Class-ParquetWriter), [ParquetReader](Class-ParquetReader), [BinaryLayout](Class-BinaryLayout#planned-changes), [BinaryRecordReader](Class-BinaryRecordReader#planned-changes), [BinaryRecordWriter](Class-BinaryRecordWriter#planned-changes), [DataTableReader](Class-DataTableReader#planned-changes)
- Issue: [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

## Measurements

<!-- chapter 3: Expected | Measured of the concept -->

Group sizes, measured before the default of `records_per_group` is decided: 500, 5,000 and 65,536, each on 1,000 and on 100,000 records of the item log, with zstd.

| Case | Expected | Measured |
|---|---|---|
| File size, per group size and table | baseline first | |
| All records loaded, per group size and table | baseline first | |
| One record in the middle read, per group size and table | baseline first | |
| Memory while writing, per group size and table | baseline first | |
