# BinaryLayout

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Describes the bytes of one record of a binary file.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Constants](#constants)<br>
&emsp;4.1\. [FIELD_INT8](#field_int8)<br>
&emsp;4.2\. [FIELD_INT16](#field_int16)<br>
&emsp;4.3\. [FIELD_INT32](#field_int32)<br>
&emsp;4.4\. [FIELD_INT64](#field_int64)<br>
&emsp;4.5\. [FIELD_UINT8](#field_uint8)<br>
&emsp;4.6\. [FIELD_UINT16](#field_uint16)<br>
&emsp;4.7\. [FIELD_UINT32](#field_uint32)<br>
&emsp;4.8\. [FIELD_UINT64](#field_uint64)<br>
&emsp;4.9\. [FIELD_FLOAT32](#field_float32)<br>
&emsp;4.10\. [FIELD_FLOAT64](#field_float64)<br>
&emsp;4.11\. [FIELD_BOOL](#field_bool)<br>
&emsp;4.12\. [FIELD_TEXT](#field_text)<br>
&emsp;4.13\. [FIELD_VECTOR2](#field_vector2)<br>
&emsp;4.14\. [FIELD_VECTOR3](#field_vector3)<br>
&emsp;4.15\. [FIELD_COLOR](#field_color)<br>
&emsp;4.16\. [FIELD_OBJECT](#field_object)<br>
&emsp;4.17\. [DEFAULT_TEXT_SIZE](#default_text_size)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [field_count](#field_count)<br>
&emsp;5.2\. [inner_layouts](#inner_layouts)<br>
&emsp;5.3\. [truncate](#truncate)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [add_field](#add_field)<br>
&emsp;6.2\. [clear](#clear)<br>
&emsp;6.3\. [create_from_class](#create_from_class)<br>
&emsp;6.4\. [create_from_data_layout](#create_from_data_layout)<br>
&emsp;6.5\. [find_field](#find_field)<br>
&emsp;6.6\. [get_field_kind](#get_field_kind)<br>
&emsp;6.7\. [get_field_name](#get_field_name)<br>
&emsp;6.8\. [get_field_offset](#get_field_offset)<br>
&emsp;6.9\. [get_field_size](#get_field_size)<br>
&emsp;6.10\. [get_record_size](#get_record_size)<br>
&emsp;6.11\. [remove_field](#remove_field)<br>
&emsp;6.12\. [set_field_kind](#set_field_kind)<br>
&emsp;6.13\. [set_field_size](#set_field_size)<br>
&emsp;6.14\. [set_text_size](#set_text_size)<br>
7\. [Example](#example)<br>
8\. [Guides](#guides)<br>
9\. [Planned Changes](#planned-changes)<br>
&emsp;9.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Description

A binary layout file holds only the records: no header, no names, no types. [BinaryLayout](Class-BinaryLayout) is the second part, the description of one record: an ordered list of fields with a name, a `FieldKind` and, for a text, a size in bytes. The order of the fields is the order of the bytes. Every record has the same size, so the record count is the file size divided by `get_record_size` and record N starts at `N * record size`.

The bytes are little-endian on every platform. A text is UTF-8 and is filled with zero bytes; a text that is longer than its field stops the call with `ERR_INVALID_DATA`, or is cut at the border of a character if `truncate` is `true`. A value that does not fit its field (an `int` in an `FIELD_INT8`, for example) also stops the call; nothing is clamped. `FIELD_VECTOR2`, `FIELD_VECTOR3` and `FIELD_COLOR` hold their parts as 32-bit floats, also in builds with double precision.

One object inside a record is a `FIELD_OBJECT` field (one presence byte) followed by its fields with dotted names, such as `reward` and `reward.gold`; the fields of an object that is not there are zero bytes. A list of objects is its own file with its own layout in `inner_layouts`, linked to the records of the outer file by the fields `index` and `parent`. A list of simple values is one text field.

Field names are written in `snake_case`; `MaxHp`, `maxHp` and `max_hp` name the same field, and a second field of the same name fails with `ERR_DUPLICATE_SYMBOL`. The layout is saved as one `.tres` file next to the data, with the inner layouts as sub-resources. The numbers of `FieldKind` are fixed and only new ones are added, so a saved layout keeps its meaning.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.3.3 | `int` | [field_count](#field_count) = `0` |
| 0.3.3 | `Dictionary[StringName, BinaryLayout]` | [inner_layouts](#inner_layouts) = `{}` |
| 0.3.3 | `bool` | [truncate](#truncate) = `false` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.3 | `int` | [add_field](#add_field)(name: StringName, kind: int, size: int = 0) |
| 0.3.3 | `void` | [clear](#clear)() |
| 0.3.3 | `BinaryLayout` | [create_from_class](#create_from_class)(type: Variant, options: DataMapperOptions = null) static |
| 0.3.3 | `BinaryLayout` | [create_from_data_layout](#create_from_data_layout)(layout: DataLayout) static |
| 0.3.3 | `int` | [find_field](#find_field)(name: String) const |
| 0.3.3 | `int` | [get_field_kind](#get_field_kind)(index: int) const |
| 0.3.3 | `StringName` | [get_field_name](#get_field_name)(index: int) const |
| 0.3.3 | `int` | [get_field_offset](#get_field_offset)(index: int) const |
| 0.3.3 | `int` | [get_field_size](#get_field_size)(index: int) const |
| 0.3.3 | `int` | [get_record_size](#get_record_size)() const |
| 0.3.3 | `void` | [remove_field](#remove_field)(index: int) |
| 0.3.3 | `int` | [set_field_kind](#set_field_kind)(index: int, kind: int) |
| 0.3.3 | `int` | [set_field_size](#set_field_size)(index: int, size: int) |
| 0.3.3 | `int` | [set_text_size](#set_text_size)(name: String, bytes: int) |

## Constants

### FIELD_INT8

`FIELD_INT8` = `0` (`FieldKind`)

A signed 8-bit number (1 byte).

### FIELD_INT16

`FIELD_INT16` = `1` (`FieldKind`)

A signed 16-bit number (2 bytes).

### FIELD_INT32

`FIELD_INT32` = `2` (`FieldKind`)

A signed 32-bit number (4 bytes).

### FIELD_INT64

`FIELD_INT64` = `3` (`FieldKind`)

A signed 64-bit number (8 bytes). The default for an `int`, an enum and flags.

### FIELD_UINT8

`FIELD_UINT8` = `4` (`FieldKind`)

An unsigned 8-bit number (1 byte).

### FIELD_UINT16

`FIELD_UINT16` = `5` (`FieldKind`)

An unsigned 16-bit number (2 bytes).

### FIELD_UINT32

`FIELD_UINT32` = `6` (`FieldKind`)

An unsigned 32-bit number (4 bytes).

### FIELD_UINT64

`FIELD_UINT64` = `7` (`FieldKind`)

An unsigned 64-bit number (8 bytes). A value above 9223372036854775807 in a file fails on reading: an `int` cannot hold it.

### FIELD_FLOAT32

`FIELD_FLOAT32` = `8` (`FieldKind`)

A 32-bit float (4 bytes). A `float` is rounded to it without a warning; a finite value that is too large for it fails.

### FIELD_FLOAT64

`FIELD_FLOAT64` = `9` (`FieldKind`)

A 64-bit float (8 bytes). The default for a `float`.

### FIELD_BOOL

`FIELD_BOOL` = `10` (`FieldKind`)

One byte, `0` or `1`. Any other byte fails on reading.

### FIELD_TEXT

`FIELD_TEXT` = `11` (`FieldKind`)

A UTF-8 text of the size of the field, filled with zero bytes. The only kind with a size of its own.

### FIELD_VECTOR2

`FIELD_VECTOR2` = `12` (`FieldKind`)

A `Vector2` as two 32-bit floats (8 bytes).

### FIELD_VECTOR3

`FIELD_VECTOR3` = `13` (`FieldKind`)

A `Vector3` as three 32-bit floats (12 bytes).

### FIELD_COLOR

`FIELD_COLOR` = `14` (`FieldKind`)

A `Color` as four 32-bit floats, red, green, blue, alpha (16 bytes).

### FIELD_OBJECT

`FIELD_OBJECT` = `15` (`FieldKind`)

The presence byte of one object inside the record (1 byte): `0` for no object, `1` for an object. The fields of the object follow with names such as `reward.gold`.

### DEFAULT_TEXT_SIZE

`DEFAULT_TEXT_SIZE` = `32`

The size in bytes of a text that a constructor or `add_field` creates without a size.

## Property Descriptions

### field_count
The number of fields. The inspector shows them as `field_0/name`, `field_0/kind` and `field_0/size` and so on. A field that is added by raising the count has no name and the kind `FIELD_INT64`.

### inner_layouts
The layouts of the lists of objects, by variable name. A list is its own file, `items.effects.bin` next to `items.bin`; a list inside it is an entry of the inner layout. A layout that holds itself is refused with `ERR_CYCLIC_LINK`.

### truncate
If `false`, a text that is longer than its field stops the call with `ERR_INVALID_DATA`. If `true`, it is cut at the last full UTF-8 character that fits.

## Method Descriptions

### add_field
Adds a field at the end. `size` is the size in bytes of a `FIELD_TEXT` (1 to 65535, `0` for `DEFAULT_TEXT_SIZE`); the other kinds have a fixed size and ignore it. Returns `ERR_INVALID_PARAMETER` for an empty name, `ERR_DUPLICATE_SYMBOL` if the layout has a field of that name, and `ERR_PARAMETER_RANGE_ERROR` for a text size out of range.

### clear
Removes all fields. `inner_layouts` stay.

### create_from_class
Returns a layout for `type`: a script class, the name of a class, or a typed `Array` or `Dictionary` of objects. `DataMapperOptions.selection` of `options` picks the variables. An `int`, an enum or flags is a `FIELD_INT64` (the number), a `float` is a `FIELD_FLOAT64`, a text, a path, a `TimeSpan`, a `DateTime` and a list of simple values are a `FIELD_TEXT` of `DEFAULT_TEXT_SIZE` bytes. One object inside is a `FIELD_OBJECT` with its fields; a list of objects is an entry of `inner_layouts` named like the variable, with the generated fields `parent` and, for a layout that owns lists, `index` (both `FIELD_INT64`; change their kind if you set `BinaryRecordOptions.key`). Returns `null` and prints an error that names the variable for a type that has no field kind (for example `Vector2i` or `Rect2`); use `DataMapperOptions.selection` or a converter of `DataMapper` to leave it out or to map it. A class that holds itself through its objects fails with the same result.

### create_from_data_layout
Returns a layout for the columns of `layout`, with the rules of `create_from_class`. Returns `null` and prints an error that names the column for a column of the type `TYPE_NIL`, a `Dictionary`, or an object or `Array` without a class.

### find_field
Returns the index of the field `name` (any of the four cases), or `-1`.

### get_field_kind
Returns the kind of the field at `index`.

### get_field_name
Returns the name of the field at `index`.

### get_field_offset
Returns the position of the field at `index` inside a record in bytes: the sum of the sizes of the fields before it.

### get_field_size
Returns the size of the field at `index` in bytes.

### get_record_size
Returns the size of one record in bytes. A reader and a writer refuse a record of more than 16 MiB with `ERR_OUT_OF_MEMORY`.

### remove_field
Removes the field at `index`; the offsets of the fields after it move.

### set_field_kind
Sets the kind of the field at `index`. A field that becomes a `FIELD_TEXT` gets `DEFAULT_TEXT_SIZE`; any other kind has its fixed size. Returns `ERR_PARAMETER_RANGE_ERROR` for an index out of range.

### set_field_size
Sets the size of the text at `index` (1 to 65535 bytes). A field of another kind has a fixed size: the call does nothing and returns `OK`.

### set_text_size
Sets the size of the text field `name` in bytes. Returns `ERR_DOES_NOT_EXIST` if the layout has no such field and `ERR_INVALID_PARAMETER` if it is not a text.

## Example

**GDScript**
```gdscript
var layout = BinaryLayout.create_from_class(Statistic)
layout.set_text_size("id", 16) # bytes
var index = layout.find_field("score")
layout.set_field_kind(index, BinaryLayout.FIELD_INT32)
print(layout.get_record_size()) # 16 + 4 = 20
```

**C#**
```csharp
var layout = BinaryLayout.CreateFromClass(type: "Statistic");
layout.SetTextSize(name: "id", bytes: 16); // bytes
int index = layout.FindField(name: "score");
layout.SetFieldKind(index: index, kind: BinaryLayout.FieldKind.Int32);
GD.Print(layout.GetRecordSize()); // 16 + 4 = 20
```

## Guides

- [Binary table format](Binary-Table-Format)
- [Compact table files](Compact-Table-Files)

## Planned Changes

### Version 0.4.0

Features: [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Constants

##### ORDER_RECORDS
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

`ORDER_RECORDS` = `0`

One record after the other, as today: `1 Sword 10`, `2 Bow 15`, `3 Axe 12`.

##### ORDER_FIELDS
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

`ORDER_FIELDS` = `1`

One field after the other: `1 2 3`, `Sword Bow Axe`, `10 15 12`.

#### Property descriptions

##### order
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

`StorageOrder` **order** = `ORDER_RECORDS`

take `ORDER_FIELDS` when you often read one field alone with [`BinaryRecordReader.read_field_values()`](Class-BinaryRecordReader#planned-changes). Take `ORDER_RECORDS` when you mostly read whole records or single ones. Every call that takes a layout follows it, and both orders give the same records back. Each entry of `inner_layouts` has its own order. On invalid input: a number that is no order is an error and changes nothing.

##### records_per_block
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

`int` **records_per_block** = `4096`

only for `ORDER_FIELDS`. The file holds the fields block by block, so a large file never has to be in memory as a whole. The last block is shorter. A larger block reads one field a little faster and takes more memory. On invalid input: a number below 1 or above 1048576 is an error and changes nothing. A block of more than 64 MiB (`records_per_block * get_record_size()`) stops the reader or writer with `ERR_OUT_OF_MEMORY`.

#### Feature #916

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

- **Does:** describes the bytes of one record, and now also the order of the values in the file.
- **Does not:** make the file smaller. Both orders have the same size. For small files take [ParquetSerializer](Class-ParquetSerializer).

Members: [order](#order), [records_per_block](#records_per_block), [ORDER_RECORDS](#order_records), [ORDER_FIELDS](#order_fields).

**The layout and the file belong together.** The file has no header, so it cannot say in which order it was written. With the wrong `order` or `records_per_block` you get wrong values, often without an error. To change the order of a file you have, read it with the old layout and write it with the new one. To change one value, see [`BinaryRecordWriter.overwrite_value()`](Class-BinaryRecordWriter#planned-changes). A game built with 0.3.x does not know `order` and reads such a file wrongly.

**GDScript**
```gdscript
var layout := BinaryLayout.create_from_class(DroppedItem)
layout.order = BinaryLayout.ORDER_FIELDS
BinaryRecordSerializer.serialize_to_file("user://drops.bin", drops, layout)
```

**C#**
```csharp
var layout = BinaryLayout.CreateFromClass(type: "DroppedItem");
layout.Order = BinaryLayout.StorageOrder.Fields;
BinaryRecordSerializer.SerializeToFile(path: "user://drops.bin", value: Variant.From(from: drops), layout: layout);
```

##### Decisions
| Question | Decision |
|---|---|
| Why not name it "Struct of Arrays"? | `ORDER_FIELDS` says what lies in the file, without a term from C++. (decided by the agent, 2026-12-19) |
| Do old layouts and files stay valid? | Yes. Without a value the order is `ORDER_RECORDS`. (decided by the agent, 2026-12-19) |
| Is there a header that names the order? | No. The file holds only values, as before, and old files stay valid. (decided by the agent, 2026-12-19) |
