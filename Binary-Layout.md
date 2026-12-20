# Binary Layout

> [!IMPORTANT]
> **VERSION:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810) [!882](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/882) [!891](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/891)

*Related: [Data Mapper](Data-Mapper), [Data Layout](Data-Layout), [CSV](CSV), [Platforms](#platforms).*

The binary layout module reads and writes fixed-size records. The file holds only the values: no header, no names, no types, no type marker. The bytes of one record are described by a `BinaryLayout`, which you pass to every call.

<!-- toc -->
**Contents**

1\. [Quick start](#quick-start)<br>
2\. [Format](#format)<br>
3\. [The layout](#the-layout)<br>
4\. [Options](#options)<br>
5\. [Lists of objects](#lists-of-objects)<br>
6\. [From the 0.3.2 binary code](#from-the-032-binary-code)<br>
7\. [Platforms](#platforms)<br>
8\. [Measurements](#measurements)
<!-- /toc -->

## Quick start

```gdscript
# A layout from a class; the text of "id" gets 16 bytes
var layout := BinaryLayout.create_from_class(Statistic)
layout.set_text_size("id", 16)
# Write and read back an array of typed objects
var entries: Array[Statistic] = []
BinaryRecordSerializer.serialize_to_file("user://statistics.bin", entries, layout)
var back: Array[Statistic] = []
BinaryRecordDeserializer.deserialize_from_file_into("user://statistics.bin", back, layout)
# Record 5000 without reading the 4999 before it
var reader := BinaryRecordReader.open("user://statistics.bin", layout)
reader.seek_record(5000)
var record: Dictionary = reader.read_record()
# A result without printing an error
var result := BinaryRecordDeserializer.try_deserialize_from_file_into("user://statistics.bin", back, layout)
if not result.is_ok():
	print(result.get_error_message(), " at record ", result.get_error_line())
```

```csharp
var layout = BinaryLayout.CreateFromClass("Statistic");
layout.SetTextSize("id", 16);
var entries = new Godot.Collections.Array<Statistic>();
BinaryRecordSerializer.SerializeToFile("user://statistics.bin", Variant.From(entries), layout);
var back = new Godot.Collections.Array<Statistic>();
BinaryRecordDeserializer.DeserializeFromFileInto("user://statistics.bin", Variant.From(back), layout);
var reader = BinaryRecordReader.Open("user://statistics.bin", layout);
reader.SeekRecord(5000);
var record = (Godot.Collections.Dictionary)reader.ReadRecord();
var result = BinaryRecordDeserializer.TryDeserializeFromFileInto("user://statistics.bin", Variant.From(back), layout);
if (!result.IsOk())
{
    GD.Print(result.GetErrorMessage(), " at record ", result.GetErrorLine());
}
```

```cpp
Ref<BinaryLayout> layout = BinaryLayout::create_from_class("Statistic");
layout->set_text_size("id", 16);
Error err = BinaryRecordSerializer::serialize_to_file("user://statistics.bin", entries, layout);
Ref<BinaryRecordReader> reader = BinaryRecordReader::open("user://statistics.bin", layout);
reader->seek_record(5000);
Variant record = reader->read_record();
Ref<DataResult> result = BinaryRecordDeserializer::try_deserialize_from_file_into("user://statistics.bin", back, layout);
```

The same code is in the test project (`minimal-test-projects/binary-layout-module`, `Example.gd` and `Example.cs`).

## Format

| Rule | Value |
|---|---|
| Byte order | little-endian on every platform |
| Header | none; the record count is the file size divided by the record size |
| Record size | fixed; a file with bytes left over is `ERR_FILE_CORRUPT` |
| Text | UTF-8, filled with zero bytes up to the size of the field; a longer text is `ERR_INVALID_DATA` unless `truncate` cuts it at a character border |
| Numbers | `int8` to `int64`, `uint8` to `uint64`, `float32`, `float64`; a value that does not fit stops the call, nothing is clamped |
| `bool` | one byte, `0` or `1` |
| `Vector2`, `Vector3`, `Color` | 2, 3 and 4 parts as `float32`, also in builds with double precision |
| Enum, flags | the number |
| One object inside | a presence byte, then its fields as `reward.gold`; the fields of an absent object are zero bytes |
| List of simple values | one text field: `melee,metal` |
| List of objects | its own file `items.effects.bin` with a `parent` field |
| Generated names | `key`, `index`, `parent`, `value`: a class variable of that name stops the call with an error naming it |

No type marker is written.

Example: `Item { id: String, score: int, reward: Reward { gold: int }, tags: Array[String] }` with `id` of 16 bytes and `score` as `int32`:

| Field | Kind | Offset | Size |
|---|---|---|---|
| `id` | text | 0 | 16 |
| `score` | int32 | 16 | 4 |
| `reward` | object | 20 | 1 |
| `reward.gold` | int64 | 21 | 8 |
| `tags` | text | 29 | 32 |

A record has 61 bytes; 100,000 records are 6,100,000 bytes.

## The layout

`BinaryLayout` is a resource: an ordered list of fields with a name, a kind and, for a text, a size in bytes. `create_from_class()` and `create_from_data_layout()` make one from a class or a `DataLayout`; `add_field()`, `set_field_kind()` and `set_field_size()` change it. Names are `snake_case` and any of the four cases matches. The numbers of `FieldKind` are fixed and only new kinds are added, so a saved layout keeps its meaning.

Save it next to the data as `<name>_binary_layout.tres` with `ResourceSaver`; the inner layouts are sub-resources of the same file. The engine never searches that file at runtime: the code always passes the layout. Types without a field kind (`Vector2i`, `Rect2`, ...) make `create_from_class()` return `null` and print the variable; leave it out with `DataMapperOptions.selection` or map it with a converter.

## Options

`BinaryRecordOptions` (no Project Settings of its own; `data_files/mapping/*` apply):

| Field | Default | Meaning |
|---|---|---|
| `key` | `""` | variable that names a record of a `Dictionary`; empty: a generated field `key` |
| `build_on_worker` | `false` | `request_` calls build objects on the worker |
| `mapping` | `null` | never null: setting `null` gives fresh default options |

A binary file always writes enum numbers and the four parts of a color, so `enum_form`, `color_form` and `name_case` of `mapping` are ignored without a warning. `selection` and converters apply.

## Lists of objects

A list of objects inside a record is a table of its own. `serialize_tables()` returns `data` and `data.effects` as bytes, a file call writes `items.bin` and `items.effects.bin` and renames them together. `BinaryLayout.inner_layouts` holds the layout of each list under the name of the variable. `deserialize()` and `deserialize_into()` refuse a layout with inner layouts; use a file call or `deserialize_tables_into()`. A missing inner file is `ERR_FILE_NOT_FOUND`.

## From the 0.3.2 binary code

`SerializerOptions.binary_layout` with `TABLE_LAYOUT_RAW` is gone. A 0.3.2 RAW file (a `uint32` row count in front, `int32` and `float32` columns) does not read with the new reader: it gives `ERR_FILE_CORRUPT` or wrong values. Re-export it from 0.3.2 as `.gdtable`. `TABLE_LAYOUT_ROWS` and `TABLE_LAYOUT_COLUMNS` keep their numbers and stay with `DataTable` until #879.

## Platforms

Web: the same bytes on every platform; reading seeks in the file and keeps one 64 KiB chunk and one record in memory; `request_` calls run on the main thread in slices; writing to `res://` in an exported game is `ERR_FILE_CANT_WRITE`. Inner files are read whole, so memory is all inner files plus the chunk. A crash between two renames of a file call with inner layouts leaves files of different saves (no roll-back).

## Measurements

Not measured yet: the build is made once for the batch, see the issue (#859). Expected values, derived from the layout above:

| Case | Expected | Measured |
|---|---|---|
| `sizeof(BinaryLayout::Field)` | 16 B | |
| 100,000 records of the example | 6,100,000 B | |
| `seek_record(99999)` + `read_record()` against record 0 | within noise | |
| 100,000 x 10 fields read | baseline first (0.3.2 `TABLE_LAYOUT_RAW` cursor) | |
