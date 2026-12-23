# SQLiteSerializer

> [!IMPORTANT]
> **CREATED IN:** [0.3.3](Whats-New-0.3.3)<br>
> **LAST UPDATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810) [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923)

**Inherits:** [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

Writes typed arrays, dictionaries and objects into a table of an SQLite database.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Method Descriptions](#method-descriptions)<br>
&emsp;3.1\. [request_serialize_to_table](#request_serialize_to_table)<br>
&emsp;3.2\. [serialize_to_table](#serialize_to_table)<br>
&emsp;3.3\. [try_serialize_to_table](#try_serialize_to_table)<br>
4\. [Example](#example)<br>
5\. [Guides](#guides)
<!-- /toc -->

## Description

[SQLiteSerializer](Class-SQLiteSerializer) writes records into a table of an open [SQLiteDatabase](Class-SQLiteDatabase). It is static; the table stores no type. A class becomes a table, every object one row:

- `int` and `bool` are `INTEGER`, `float` is `REAL`, text is `TEXT`, [PackedByteArray](https://docs.godotengine.org/en/stable/classes/class_packedbytearray.html) is `BLOB`.
- Enums, colors, paths and lists of simple values are `TEXT` in the form of [SQLiteOptions.mapping](Class-SQLiteOptions#mapping).
- A value with parts gets one column per part: `"position.x"`, `"position.y"`.
- An object inside is spread into columns (`"reward.gold"`); a list of objects is its own table `"quests.objectives"` with a `parent` column.

The declared type carries the type name after the affinity, such as `INTEGER bool` or `TEXT color`, so [SQLiteDatabase.get_table_layout](Class-SQLiteDatabase) reads the types back. Names are always quoted.

A missing table is created. An existing table matches when it has a column of the same name and affinity for every variable: its rows and the rows of its inner tables are replaced; a missing column is added with a warning. A table without the key column, with a column of another affinity, or with an extra `NOT NULL` column without default is left as it is (`ERR_INVALID_DATA`). One call runs in one `SAVEPOINT`, so it also works inside a transaction of the caller.

Errors: a `null` or closed database gives `ERR_UNCONFIGURED`, a read-only database `ERR_FILE_CANT_WRITE` (`ERR_READ_ONLY` with `application/run/specific_errors` on), a table name that is empty, holds a `.` or starts with `sqlite_` `ERR_INVALID_PARAMETER`, a variable named `key`, `index`, `parent` or `value` `ERR_DUPLICATE_SYMBOL`, a database held by a request `ERR_BUSY`.

The `try_` call returns a [DataResult](Class-DataResult) and prints nothing. The `request_` call returns a [LoadRequest](Class-LoadRequest).


See [SQLite](SQLite).

## Methods

| Version | Return | Method |
|---|---|---|
| 0.3.3 | `LoadRequest` | [request_serialize_to_table](#request_serialize_to_table)(db: SQLiteDatabase, table: String, value: Variant, options: SQLiteOptions = null) static |
| 0.3.3 | `int` | [serialize_to_table](#serialize_to_table)(db: SQLiteDatabase, table: String, value: Variant, options: SQLiteOptions = null) static |
| 0.3.3 | `DataResult` | [try_serialize_to_table](#try_serialize_to_table)(db: SQLiteDatabase, table: String, value: Variant, options: SQLiteOptions = null) static |

## Method Descriptions

### request_serialize_to_table
Starts [serialize_to_table](#serialize_to_table) as a [LoadRequest](Class-LoadRequest). The objects become values at once; the SQL runs on a worker thread inside one transaction. Until the request has finished, failed or was canceled, the request holds `db`: every other call on it returns `ERR_BUSY`. A database in a transaction of the caller fails the request with `ERR_BUSY`. `LoadRequest.cancel` rolls the transaction back.

### serialize_to_table
Writes `value` (a typed [Array](https://docs.godotengine.org/en/stable/classes/class_array.html), a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) of records or one object) into `table` of `db` and returns `OK`. On failure, prints the error, changes nothing and returns the error code.

### try_serialize_to_table
Same as [serialize_to_table](#serialize_to_table), but returns a [DataResult](Class-DataResult) with the error, its message and the warnings (such as an added column). Never prints.

## Example

**GDScript**
```gdscript
var db := SQLiteDatabase.new()
db.open("user://game.db")
var options := SQLiteOptions.new()
options.key = "id"
SQLiteSerializer.serialize_to_table(db, "items", items, options)
```

**C#**
```csharp
var db = new SQLiteDatabase();
db.Open("user://game.db");
var options = new SQLiteOptions();
options.Key = "id";
SQLiteSerializer.SerializeToTable(db, "items", items, options);
```

## Guides

- [SQLite](SQLite)
