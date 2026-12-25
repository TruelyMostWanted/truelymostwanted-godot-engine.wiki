# SQLiteDatabase

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#252](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/252)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A connection to an SQLite database file.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Methods](#methods)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum OpenMode](#enum-openmode)<br>
4\. [What Applies When](#what-applies-when)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [begin_transaction](#begin_transaction)<br>
&emsp;5.2\. [close](#close)<br>
&emsp;5.3\. [commit](#commit)<br>
&emsp;5.4\. [execute](#execute)<br>
&emsp;5.5\. [get_changes](#get_changes)<br>
&emsp;5.6\. [get_column_count](#get_column_count)<br>
&emsp;5.7\. [get_column_names](#get_column_names)<br>
&emsp;5.8\. [get_columns](#get_columns)<br>
&emsp;5.9\. [get_database_path](#get_database_path)<br>
&emsp;5.10\. [get_last_error](#get_last_error)<br>
&emsp;5.11\. [get_last_error_message](#get_last_error_message)<br>
&emsp;5.12\. [get_last_insert_rowid](#get_last_insert_rowid)<br>
&emsp;5.13\. [get_open_mode](#get_open_mode)<br>
&emsp;5.14\. [get_row_count](#get_row_count)<br>
&emsp;5.15\. [get_table_names](#get_table_names)<br>
&emsp;5.16\. [has_table](#has_table)<br>
&emsp;5.17\. [is_in_transaction](#is_in_transaction)<br>
&emsp;5.18\. [is_open](#is_open)<br>
&emsp;5.19\. [open](#open)<br>
&emsp;5.20\. [prepare](#prepare)<br>
&emsp;5.21\. [query](#query)<br>
&emsp;5.22\. [rollback](#rollback)<br>
6\. [Example](#example)<br>
7\. [Guides](#guides)
<!-- /toc -->

## Description

`SQLiteDatabase` opens an SQLite 3 database file and runs SQL on it. It is a [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html): `.db`, `.sqlite`, `.sqlite3` and `.db3` files load with `load()`.

- **Files:** all file access goes through [FileAccess](https://docs.godotengine.org/en/stable/classes/class_fileaccess.html), so databases work in `user://`, in absolute paths, and read-only in `res://` and exported PCK files. See [What Applies When](#what-applies-when).
- **Errors:** methods return an `Error`; `get_last_error_message()` gives the details of the last failure.
- **Build:** FTS5 full-text search, the JSON functions and the math functions are included. Write-ahead logging (WAL) and loadable extensions are not available.
- **No locks:** open each database file through one `SQLiteDatabase` at a time, and use one `SQLiteDatabase` from one thread at a time.

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.1.0 | `Error` | [begin_transaction](#begin_transaction)() |
| 0.1.0 | `void` | [close](#close)() |
| 0.1.0 | `Error` | [commit](#commit)() |
| 0.1.0 | `Error` | [execute](#execute)(sql: `String`, params: `Variant` = `null`) |
| 0.1.0 | `int` | [get_changes](#get_changes)() const |
| 0.1.0 | `int` | [get_column_count](#get_column_count)(table: `String`) |
| 0.1.0 | `PackedStringArray` | [get_column_names](#get_column_names)(table: `String`) |
| 0.1.0 | `SQLiteColumn[]` | [get_columns](#get_columns)(table: `String`) |
| 0.1.0 | `String` | [get_database_path](#get_database_path)() const |
| 0.1.0 | `Error` | [get_last_error](#get_last_error)() const |
| 0.1.0 | `String` | [get_last_error_message](#get_last_error_message)() const |
| 0.1.0 | `int` | [get_last_insert_rowid](#get_last_insert_rowid)() const |
| 0.1.0 | `OpenMode` | [get_open_mode](#get_open_mode)() const |
| 0.1.0 | `int` | [get_row_count](#get_row_count)(table: `String`) |
| 0.1.0 | `PackedStringArray` | [get_table_names](#get_table_names)() |
| 0.1.0 | `bool` | [has_table](#has_table)(table: `String`) |
| 0.1.0 | `bool` | [is_in_transaction](#is_in_transaction)() const |
| 0.1.0 | `bool` | [is_open](#is_open)() const |
| 0.1.0 | `Error` | [open](#open)(path: `String` = `""`, mode: `OpenMode` = `2`) |
| 0.1.0 | `SQLiteStatement` | [prepare](#prepare)(sql: `String`) |
| 0.1.0 | `Dictionary[]` | [query](#query)(sql: `String`, params: `Variant` = `null`) |
| 0.1.0 | `Error` | [rollback](#rollback)() |

## Enumerations

### enum OpenMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `OPEN_MODE_READ_ONLY` | 0 | Opens an existing database for reading. Required for databases in `res://`. |
| 0.1.0 | `OPEN_MODE_READ_WRITE` | 1 | Opens an existing database for reading and writing. |
| 0.1.0 | `OPEN_MODE_CREATE` | 2 | Opens a database for reading and writing and creates the file if it does not exist. |

C#: `SQLiteDatabase.OpenMode`, for example `SQLiteDatabase.OpenMode.Create`.

## What Applies When

| When | What applies or shows |
|---|---|
| A file ends in `.db`, `.sqlite`, `.sqlite3` or `.db3` | It can be loaded with `load()` or assigned to an exported property. Loading only creates the object; `open()` without a path then opens the loaded file. The files are exported as they are. |
| The same file is loaded again with `load()` | `load()` returns the same object for the same file while it is in use. For a second, separate connection, create one with `SQLiteDatabase.new()` and open the path explicitly. |
| Such a file is selected in the editor | Its tables are shown in the Inspector; the **Edit** button next to a table opens a window to edit, insert and delete its rows. |
| The database is in `res://` | It is read-only for scripts, also in the editor (the Inspector's table editor can still change it). To modify a database shipped with the project, copy it to `user://` first, for example with [`DirAccess.copy_absolute()`](https://docs.godotengine.org/en/latest/classes/class_diraccess.html#class-diraccess-method-copy-absolute). |
| The game runs on the Web | `user://` is stored in IndexedDB. The rollback journal is kept in memory and the database file is written to IndexedDB on every commit. |
| A schema method (`get_table_names()`, `has_table()`, `get_columns()`, `get_column_names()`, `get_column_count()`, `get_row_count()`) gets a table name | It takes a plain table name (no schema prefix) and never pastes it into SQL unquoted. |
| A schema method gets an unknown table | It returns an empty result or `-1` and sets `get_last_error()` to `ERR_DOES_NOT_EXIST`. |

## Method Descriptions

### begin_transaction
`Error` **begin_transaction**()

Starts a transaction (`BEGIN`). Changes become permanent with `commit()` or are discarded with `rollback()`. Grouping many writes into one transaction is much faster than writing them one by one.

### close
`void` **close**()

Closes the database and finalizes the [SQLiteStatement](Class-SQLiteStatement)s prepared from it: they stop working, and the file is no longer held open. Does nothing if the database is not open. The database is also closed when the `SQLiteDatabase` is freed.

### commit
`Error` **commit**()

Commits the current transaction (`COMMIT`). Returns `ERR_QUERY_FAILED` if no transaction is active.

### execute
`Error` **execute**(sql: `String`, params: `Variant` = `null`)

Runs `sql`, which may contain several statements separated by `;`. Result rows are discarded; use `query()` to read them. `params` is an [Array](https://docs.godotengine.org/en/stable/classes/class_array.html) (positional placeholders) or a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) (named placeholders) and is bound to every statement that has placeholders; their number must match.

Positional placeholders are `?` and `?1`, named ones `:name`, `@name` and `$name`; the keys of the dictionary are written without the prefix. Values map to SQLite types as follows: `null` to NULL, `bool` and `int` to INTEGER, `float` to REAL, [String](https://docs.godotengine.org/en/stable/classes/class_string.html) and [StringName](https://docs.godotengine.org/en/stable/classes/class_stringname.html) to TEXT, [PackedByteArray](https://docs.godotengine.org/en/stable/classes/class_packedbytearray.html) to BLOB. Other types are rejected with `ERR_INVALID_PARAMETER`.

Returns `OK` on success, `ERR_UNCONFIGURED` if the database is not open, `ERR_INVALID_PARAMETER` for missing or unsupported parameters, `ERR_FILE_NO_PERMISSION` when writing to a read-only database, and `ERR_QUERY_FAILED` for other SQL errors (see `get_last_error_message()`).

### get_changes
`int` **get_changes**() const

Returns the number of rows inserted, changed or deleted by the last `INSERT`, `UPDATE` or `DELETE` statement.

### get_column_count
`int` **get_column_count**(table: `String`)

Returns the number of columns of `table`, or `-1` if there is no such table.

### get_column_names
`PackedStringArray` **get_column_names**(table: `String`)

Returns the names of the columns of `table` in table order. Empty if there is no such table.

### get_columns
`SQLiteColumn[]` **get_columns**(table: `String`)

Returns the columns of `table` in table order, with their declared type, affinity, `NOT NULL` constraint, default value and position in the primary key. Empty if there is no such table.

**GDScript**
```gdscript
for column in db.get_columns("items"):
	print(column.name, " ", column.declared_type, " key: ", column.primary_key_index)
```

### get_database_path
`String` **get_database_path**() const

Returns the path the database was opened with, or an empty string if it is not open. Unlike `Resource.resource_path`, which is the file the resource was loaded from, this is also set for a database created with `SQLiteDatabase.new()`.

### get_last_error
`Error` **get_last_error**() const

Returns the result of the last operation on this database or on one of its statements, `OK` if it succeeded.

### get_last_error_message
`String` **get_last_error_message**() const

Returns the message of the last failed operation, for example `near "SELEC": syntax error`. Empty if the last operation succeeded. SQL errors are not printed to the output.

### get_last_insert_rowid
`int` **get_last_insert_rowid**() const

Returns the `rowid` of the last row inserted through this connection, or `0` if no row was inserted. For a table with an `INTEGER PRIMARY KEY` column, this is the value of that column.

### get_open_mode
`OpenMode` **get_open_mode**() const

Returns the mode the database was opened with.

### get_row_count
`int` **get_row_count**(table: `String`)

Returns the number of rows in `table` (`SELECT COUNT(*)`), or `-1` if there is no such table.

**Note:** SQLite reads the whole table to count its rows, which takes a while for big tables.

### get_table_names
`PackedStringArray` **get_table_names**()

Returns the names of the tables in the database, sorted by name. Virtual tables (such as FTS5 tables) are included; views, SQLite's internal `sqlite_*` tables and the shadow tables of virtual tables are not.

### has_table
`bool` **has_table**(table: `String`)

Returns `true` if the database has a table named `table`, ignoring case like SQLite does. Only tables listed by `get_table_names()` count.

### is_in_transaction
`bool` **is_in_transaction**() const

Returns `true` while a transaction started with `begin_transaction()` (or `BEGIN`) is active.

### is_open
`bool` **is_open**() const

Returns `true` if the database is open.

### open
`Error` **open**(path: `String` = `""`, mode: `OpenMode` = `2`)

Opens the database at `path`, closing a database that is already open. `path` can be any path [FileAccess](https://docs.godotengine.org/en/stable/classes/class_fileaccess.html) can open, such as `user://save.db` or `res://data/items.db`.

If `path` is empty, opens the file this resource was loaded from (see `Resource.resource_path`). A loaded file in `res://` then always opens with `OPEN_MODE_READ_ONLY`. Returns `ERR_INVALID_PARAMETER` if the database was not loaded from a file.

Returns `ERR_FILE_NOT_FOUND` if the file does not exist and `mode` is not `OPEN_MODE_CREATE`, `ERR_FILE_NO_PERMISSION` for a writable mode on a `res://` path, `ERR_FILE_CORRUPT` if the file is not an SQLite database, and `ERR_FILE_CANT_OPEN` if the file can't be opened.

A database file loaded with `load()`:

**GDScript**
```gdscript
var db: SQLiteDatabase = load("res://data/items.db")
db.open() # Read-only, like every file in res://.
for table in db.get_table_names():
	print(table, ": ", db.get_row_count(table), " rows")
```

**C#**
```csharp
var db = GD.Load<SQLiteDatabase>("res://data/items.db");
db.Open(); // Read-only, like every file in res://.
foreach (string table in db.GetTableNames())
{
    GD.Print(table, ": ", db.GetRowCount(table), " rows");
}
foreach (SQLiteColumn column in db.GetColumns("items"))
{
    GD.Print(column.Name, " ", column.DeclaredType, " key: ", column.PrimaryKeyIndex);
}
```

**C++ (GDExtension)**
```cpp
Ref<SQLiteDatabase> db = ResourceLoader::get_singleton()->load("res://data/items.db");
db->open(); // Read-only, like every file in res://.
PackedStringArray tables = db->get_table_names();
for (const String &table : tables) {
	UtilityFunctions::print(table, ": ", db->get_row_count(table), " rows");
}
TypedArray<SQLiteColumn> columns = db->get_columns("items");
for (int i = 0; i < columns.size(); i++) {
	Ref<SQLiteColumn> column = columns[i];
	UtilityFunctions::print(column->get_name(), " ", column->get_declared_type(), " key: ", column->get_primary_key_index());
}
```

### prepare
`SQLiteStatement` **prepare**(sql: `String`)

Compiles the first statement of `sql` into an [SQLiteStatement](Class-SQLiteStatement) that can be bound and run many times. Returns `null` on failure; see `get_last_error()` and `get_last_error_message()`.

### query
`Dictionary[]` **query**(sql: `String`, params: `Variant` = `null`)

Runs `sql` like `execute()` and returns its result rows. Each row is a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) that maps column names to values. If `sql` contains several statements, the rows of all of them are returned. Returns an empty array on failure; check `get_last_error()` to tell a failure from an empty result.

Results come back as `int`, `float`, [String](https://docs.godotengine.org/en/stable/classes/class_string.html), [PackedByteArray](https://docs.godotengine.org/en/stable/classes/class_packedbytearray.html) or `null`.

### rollback
`Error` **rollback**()

Discards the changes of the current transaction (`ROLLBACK`). Returns `ERR_QUERY_FAILED` if no transaction is active.

## Example

**GDScript**
```gdscript
var db = SQLiteDatabase.new()
if db.open("user://save.db") != OK:
	push_error(db.get_last_error_message())
	return
db.execute("CREATE TABLE IF NOT EXISTS scores (name TEXT, points INTEGER);")
db.execute("INSERT INTO scores VALUES (?, ?);", ["Ada", 120])
for row in db.query("SELECT name, points FROM scores WHERE points > :min;", { "min": 100 }):
	print(row.name, ": ", row.points)
db.close()
```

**C#**
```csharp
var db = new SQLiteDatabase();
if (db.Open("user://save.db") != Error.Ok)
{
    GD.PushError(db.GetLastErrorMessage());
    return;
}
db.Execute("CREATE TABLE IF NOT EXISTS scores (name TEXT, points INTEGER);");
db.Execute("INSERT INTO scores VALUES (?, ?);", new Godot.Collections.Array { "Ada", 120 });
foreach (var row in db.Query("SELECT name, points FROM scores WHERE points > :min;",
    new Godot.Collections.Dictionary { { "min", 100 } }))
{
    GD.Print(row["name"], ": ", row["points"]);
}
db.Close();
```

**C++ (GDExtension)**
```cpp
Ref<SQLiteDatabase> db;
db.instantiate();
if (db->open("user://save.db") != OK) {
	UtilityFunctions::push_error(db->get_last_error_message());
	return;
}
db->execute("CREATE TABLE IF NOT EXISTS scores (name TEXT, points INTEGER);");
Array params;
params.push_back("Ada");
params.push_back(120);
db->execute("INSERT INTO scores VALUES (?, ?);", params);
db->close();
```

## Guides

- [Guide: SQLite](SQLite)
