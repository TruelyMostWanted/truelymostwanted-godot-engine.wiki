# BinaryRecordWriter

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes records into a binary layout file.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [close](#close)<br>
&emsp;3.2\. [get_result](#get_result)<br>
&emsp;3.3\. [is_open](#is_open)<br>
&emsp;3.4\. [open](#open)<br>
&emsp;3.5\. [write_record](#write_record)<br>
&emsp;3.6\. [write_records](#write_records)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)<br>
6\. [Planned Changes](#planned-changes)<br>
&emsp;6.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Description

[BinaryRecordWriter](Class-BinaryRecordWriter) writes flat records as the fixed-size records of a [BinaryLayout](Class-BinaryLayout). It writes `<path>.tmp` and renames it over the file in `close`; a writer that is freed without `close`, or after an error, deletes the temp file and leaves the old file as it was. One buffer of 64 KiB and one record are in memory. The layout is copied when the file is opened.

A record is a `Dictionary` with the names of the fields as keys (any of the four cases). A field the record does not have is written as zero bytes; a key that is no field is skipped; both are counted in the warnings of `get_result`. An integer that does not fit its field and a text that holds U+0000 or is too long (without `BinaryLayout.truncate`) fail with `ERR_INVALID_DATA`; nothing is clamped. Rounding to 32 bits (a `float` in a `BinaryLayout.FIELD_FLOAT32`, the parts of a vector or color) is accepted; a finite value that is too large for 32 bits fails. For a `BinaryLayout.FIELD_OBJECT` field the value is `true` (the object is there) or `false` and `null`; the fields of an object that is not there are written as zero bytes.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.3 | `int` | [close](#close)() |
| 0.3.3 | `DataResult` | [get_result](#get_result)() const |
| 0.3.3 | `bool` | [is_open](#is_open)() const |
| 0.3.3 | `BinaryRecordWriter` | [open](#open)(path: String, layout: BinaryLayout) static |
| 0.3.3 | `int` | [write_record](#write_record)(record: Variant) |
| 0.3.3 | `int` | [write_records](#write_records)(records: Array) |

## Method Descriptions

### close
Writes what is left and renames the temp file over the file. Returns the first error of the writer, or `OK`.

### get_result
Returns the state of the writer: the first error, or `OK`, and the warnings.

### is_open
Returns `true` if the file is open for writing.

### open
Opens the temp file of `path` for writing. Always returns a writer; after a failed open `is_open` is `false` and `get_result` holds the error.

### write_record
Writes one record, a `Dictionary`. Returns the first error of the writer, or `OK`. After an error every call returns it and the file is not changed.

### write_records
Writes the records of `records` one after the other. Stops at the first error.

## Example

**GDScript**
```gdscript
var writer = BinaryRecordWriter.open("user://statistics.bin", layout)
writer.write_record({ "id": "kills", "score": 3 })
writer.close()
```

**C#**
```csharp
var writer = BinaryRecordWriter.Open(path: "user://statistics.bin", layout: layout);
writer.WriteRecord(record: new Godot.Collections.Dictionary { { "id", "kills" }, { "score", 3 } });
writer.Close();
```

## Guides

- [Compact table files](Compact-Table-Files)

## Planned Changes

### Version 0.4.0

Features: [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `BinaryRecordWriter` | [open_existing](#open_existing)(path: `String`, layout: `BinaryLayout`) static |
| 0.4.0 | `Error` | [overwrite_value](#overwrite_value)(index: `int`, field: `String`, value: `Variant`) |

#### Method descriptions

##### open_existing
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

`BinaryRecordWriter` **open_existing**(path: `String`, layout: `BinaryLayout`) static

Opens a file to overwrite values in it. It makes no temp file. It always returns a writer. On invalid input `is_open()` is `false`, the file is not changed and `get_result()` has the reason:

| Reason | Error |
|---|---|
| The file does not exist | `ERR_FILE_NOT_FOUND` |
| The file is no whole number of records of this layout | `ERR_FILE_CORRUPT` |
| The file is read-only, such as `res://` in an exported game | `ERR_FILE_CANT_WRITE` |
| The layout has no fields | `ERR_UNCONFIGURED` |
| A background save still writes this file | `ERR_BUSY` |

##### overwrite_value
> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

`Error` **overwrite_value**(index: `int`, field: `String`, value: `Variant`)

Writes one value. `index` is the record, counted from 0 as in `seek_record()`. `field` matches in any of the four cases, a field of an object is `"reward.gold"`. It works in both orders. The values follow the rules of `write_record()`. On invalid input it prints and returns the error, no byte changes, and you can go on with the next value. `get_result()` keeps the last error:

| Reason | Error |
|---|---|
| The record is outside the file | `ERR_PARAMETER_RANGE_ERROR` |
| The layout has no such field | `ERR_DOES_NOT_EXIST` |
| The value has the wrong type, `null` too | `ERR_INVALID_DATA` |
| The number does not fit the field, such as 300 in a `FIELD_UINT8` | `ERR_INVALID_DATA` |
| The text has more bytes than the field. With `truncate` it is cut. | `ERR_INVALID_DATA` |
| The object of `reward.gold` is not there in this record | `ERR_INVALID_DATA` |
| The field is a `FIELD_OBJECT` itself | `ERR_INVALID_PARAMETER` |
| The writer comes from `open()` | `ERR_UNAVAILABLE` |

#### Feature #916

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)

- **Does:** writes records step by step, in the order the layout names. Overwrites single values of a file that exists.
- **Does not:** choose the order. That is `order` of [BinaryLayout](Class-BinaryLayout#planned-changes).

Members: [open_existing](#open_existing), [overwrite_value](#overwrite_value).

##### Overwrite one value
One price in a file of 100,000 records is wrong. Every field has a fixed size, so the layout knows where the value stands, and the game writes only these bytes. The rest of the file is not touched.

**GDScript**
```gdscript
var writer := BinaryRecordWriter.open_existing("user://drops.bin", layout)
if writer.overwrite_value(1, "price", 20) != OK:
    print("The price stays as it was.")
writer.close()
```

**C#**
```csharp
var writer = BinaryRecordWriter.OpenExisting(path: "user://drops.bin", layout: layout);
if (writer.OverwriteValue(index: 1, field: "price", value: 20) != Error.Ok)
{
    GD.Print("The price stays as it was.");
}
writer.Close();
```

A layout of the same record size but with another `order` cannot be noticed. Then the value lands in the wrong place.

- **Shorter text:** the rest of the field is filled with zero bytes.
- **The game crashes:** at most the value it was writing is wrong, for example half a text. The file keeps its size, and all other values can be read. Overwrite the value again to repair it.
- **`close()`** closes the file and returns the first error of the disk, or `OK`. Without `close()` the values written so far stay too.
- **Web:** `user://` is stored for the next visit when the file is closed, so call `close()`.
- **Not possible:** `write_record()` after `open_existing()` returns `ERR_UNAVAILABLE`. New or removed records need a new file.
- **Reading at the same time:** a [BinaryRecordReader](Class-BinaryRecordReader) that is open may still give the old value. Open it again.
- Thread: one writer belongs to one thread at a time.

##### Field order
With `BinaryLayout.ORDER_FIELDS` a writer from `open()` behaves like this:

| Call | Behaviour |
|---|---|
| `open()` | A block of more than 64 MiB fails with `ERR_OUT_OF_MEMORY`. The message names `records_per_block`. |
| `write_record()` | Collects the record. When `records_per_block` records are there, the block goes to the temp file. |
| `close()` | Writes the last, shorter block and puts the file in place. |

- Memory: one block. With the default of 4096 records of 117 bytes that is 479 KB.
- A wrong value stops the writer as before, with the number of the record. The old file stays.

##### Decisions
| Question | Decision |
|---|---|
| Must I write the whole file to change one number? | No. The value is overwritten at its place. (decided by me, 2026-12-19) |
| Why no class of its own? | This class writes binary records already, and the rules for values are the same. The name `open_existing()` says that the file stays. (decided by the agent, 2026-12-19) |
| Why is there no temp file here? | It would be a copy of the whole file for one value. For a save that must be whole or not at all, take `open()` or [BinaryRecordSerializer](Class-BinaryRecordSerializer). (decided by the agent, 2026-12-19) |
| Does a wrong value stop the writer? | Not here. Nothing was written, so the next value can follow. (decided by the agent, 2026-12-19) |
| Why can I not overwrite a `FIELD_OBJECT`? | Its fields would have to change with it. That is more than one value. (decided by the agent, 2026-12-19) |
