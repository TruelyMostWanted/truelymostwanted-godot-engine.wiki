# SQLiteDeserializer

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Reads a table of an SQLite database as typed arrays, dictionaries and objects.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [deserialize_table](#deserialize_table)<br>
&emsp;3.2\. [deserialize_table_into](#deserialize_table_into)<br>
&emsp;3.3\. [request_deserialize_table_into](#request_deserialize_table_into)<br>
&emsp;3.4\. [try_deserialize_table](#try_deserialize_table)<br>
&emsp;3.5\. [try_deserialize_table_into](#try_deserialize_table_into)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

[SQLiteDeserializer](Class-SQLiteDeserializer) reads the rows of a table of an open [SQLiteDatabase](Class-SQLiteDatabase). It is static; the caller names the type (a class, a script, a typed [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) or [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html)) or passes a target to fill. Rows come in insertion order (a `WITHOUT ROWID` table in key order) and by column name: a `NULL` cell or a missing column keeps the default of the variable. With a type, the inner tables of its lists of objects are read; a missing one gives `ERR_FILE_NOT_FOUND`. Without a type (`null`) the rows come back as plain values with every inner table `<table>.*`.

A typed [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) is keyed by [SQLiteOptions.key](Class-SQLiteOptions#key), or by the single primary key column of the table; a table without one gives `ERR_INVALID_PARAMETER`. One object needs a table with one row, else `ERR_INVALID_DATA`.


See [SQLite](SQLite).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `Variant` | [deserialize_table](#deserialize_table)(db: SQLiteDatabase, table: String, type: Variant, options: SQLiteOptions = null) static |
| 0.3.3 | `int` | [deserialize_table_into](#deserialize_table_into)(db: SQLiteDatabase, table: String, target: Variant, options: SQLiteOptions = null) static |
| 0.3.3 | `LoadRequest` | [request_deserialize_table_into](#request_deserialize_table_into)(db: SQLiteDatabase, table: String, target: Variant, options: SQLiteOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_table](#try_deserialize_table)(db: SQLiteDatabase, table: String, type: Variant, options: SQLiteOptions = null) static |
| 0.3.3 | `DataResult` | [try_deserialize_table_into](#try_deserialize_table_into)(db: SQLiteDatabase, table: String, target: Variant, options: SQLiteOptions = null) static |

## Method Descriptions

### deserialize_table
Reads `table` of `db` as `type` and returns the value. On failure, prints the error and returns `null`.

### deserialize_table_into
Reads `table` of `db` into `target`: a typed [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) or [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) gets the records, an object or a [Node](https://docs.godotengine.org/en/stable/classes/class_node.html) the one row. Returns `OK`, or prints the error and returns its code.

### request_deserialize_table_into
Starts [deserialize_table_into](#deserialize_table_into) as a [LoadRequest](Class-LoadRequest). The rows are read on a worker thread inside one transaction; `target` is filled on the main thread unless [SQLiteOptions.build_on_worker](Class-SQLiteOptions#build_on_worker) is set. Until the request has finished, failed or was canceled, every other call on `db` returns `ERR_BUSY`.

### try_deserialize_table
Same as [deserialize_table](#deserialize_table), but returns a [DataResult](Class-DataResult) with the value or the error and the warnings. Never prints.

### try_deserialize_table_into
Same as [deserialize_table_into](#deserialize_table_into), but returns a [DataResult](Class-DataResult) with the error and the warnings. Never prints.

## Example

**GDScript**
```gdscript
var items: Array[Item] = []
SQLiteDeserializer.deserialize_table_into(db, "items", items)
```

**C#**
```csharp
var items = SQLiteDeserializer.DeserializeTable<Godot.Collections.Array<Item>>(db, "items");
```

## Guides

- [SQLite](SQLite)
