# SQLiteDatabase

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html)

A connection to an SQLite database file.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Methods](#methods)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum OpenMode](#enum-openmode)<br>
5\. [Method Descriptions](#method-descriptions)<br>
&emsp;5.1\. [begin_transaction](#begin_transaction)<br>
&emsp;5.2\. [close](#close)<br>
&emsp;5.3\. [commit](#commit)<br>
&emsp;5.4\. [execute](#execute)<br>
&emsp;5.5\. [get_changes](#get_changes)<br>
&emsp;5.6\. [get_last_error](#get_last_error)<br>
&emsp;5.7\. [get_last_error_message](#get_last_error_message)<br>
&emsp;5.8\. [get_last_insert_rowid](#get_last_insert_rowid)<br>
&emsp;5.9\. [get_open_mode](#get_open_mode)<br>
&emsp;5.10\. [get_path](#get_path)<br>
&emsp;5.11\. [is_in_transaction](#is_in_transaction)<br>
&emsp;5.12\. [is_open](#is_open)<br>
&emsp;5.13\. [open](#open)<br>
&emsp;5.14\. [prepare](#prepare)<br>
&emsp;5.15\. [query](#query)<br>
&emsp;5.16\. [rollback](#rollback)
<!-- /toc -->

## Description

`SQLiteDatabase` opens an SQLite 3 database file and runs SQL on it. All file access goes through [FileAccess](https://docs.godotengine.org/en/stable/classes/class_fileaccess.html), so databases work in `user://` (also on the Web, where `user://` is stored in IndexedDB), in absolute paths, and read-only in `res://` and exported PCK files.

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

Parameters are an `Array` for positional placeholders (`?`, `?1`) or a `Dictionary` for named placeholders (`:name`, `@name`, `$name`; keys without the prefix). Values map to SQLite types as follows: `null` to NULL, `bool` and `int` to INTEGER, `float` to REAL, `String` and `StringName` to TEXT, `PackedByteArray` to BLOB. Other types are rejected with `ERR_INVALID_PARAMETER`. Results come back as `int`, `float`, `String`, `PackedByteArray` or `null`.

Methods return an `Error`; `get_last_error_message()` gives the details of the last failure. SQL errors are not printed to the output.

The build includes FTS5 full-text search, the JSON functions and the math functions. Write-ahead logging (WAL) and loadable extensions are not available. Locks are not used: open each database file through one `SQLiteDatabase` at a time, and use one `SQLiteDatabase` from one thread at a time.

**Note:** Databases in `res://` are read-only, also in the editor. To modify a database shipped with the project, copy it to `user://` first, for example with `DirAccess.copy_absolute()`.

**Note:** On the Web, the rollback journal is kept in memory and the database file is written to IndexedDB on every commit.

## Tutorials

- [Guide: SQLite](SQLite)

## Methods

| Return | Signature |
|---|---|
| `Error` | [begin_transaction](#begin_transaction)() |
| `void` | [close](#close)() |
| `Error` | [commit](#commit)() |
| `Error` | [execute](#execute)(sql: `String`, params: `Variant` = `null`) |
| `int` | [get_changes](#get_changes)() const |
| `Error` | [get_last_error](#get_last_error)() const |
| `String` | [get_last_error_message](#get_last_error_message)() const |
| `int` | [get_last_insert_rowid](#get_last_insert_rowid)() const |
| `SQLiteDatabase.OpenMode` | [get_open_mode](#get_open_mode)() const |
| `String` | [get_path](#get_path)() const |
| `bool` | [is_in_transaction](#is_in_transaction)() const |
| `bool` | [is_open](#is_open)() const |
| `Error` | [open](#open)(path: `String`, mode: `SQLiteDatabase.OpenMode` = `2`) |
| `SQLiteStatement` | [prepare](#prepare)(sql: `String`) |
| `Array[Dictionary]` | [query](#query)(sql: `String`, params: `Variant` = `null`) |
| `Error` | [rollback](#rollback)() |

## Enumerations

### enum OpenMode

C#: `SQLiteDatabase.OpenMode`, for example `SQLiteDatabase.OpenMode.Create`.

| Constant | Value | Description |
|---|---|---|
| `OPEN_MODE_READ_ONLY` | 0 | Opens an existing database for reading. Required for databases in `res://`. |
| `OPEN_MODE_READ_WRITE` | 1 | Opens an existing database for reading and writing. |
| `OPEN_MODE_CREATE` | 2 | Opens a database for reading and writing and creates the file if it does not exist. |

## Method Descriptions

### begin_transaction

`Error` **begin_transaction**()

Starts a transaction (`BEGIN`). Changes become permanent with `commit()` or are discarded with `rollback()`. Grouping many writes into one transaction is much faster than writing them one by one.

### close

`void` **close**()

Closes the database. `SQLiteStatement`s prepared from it stop working. Does nothing if the database is not open. The database is also closed when the `SQLiteDatabase` is freed.

### commit

`Error` **commit**()

Commits the current transaction (`COMMIT`). Returns `ERR_QUERY_FAILED` if no transaction is active.

### execute

`Error` **execute**(sql: `String`, params: `Variant` = `null`)

Runs `sql`, which may contain several statements separated by `;`. Result rows are discarded; use `query()` to read them. `params` is an `Array` (positional placeholders) or a `Dictionary` (named placeholders) and is bound to every statement that has placeholders; their number must match.

Returns `OK` on success, `ERR_UNCONFIGURED` if the database is not open, `ERR_INVALID_PARAMETER` for missing or unsupported parameters, `ERR_FILE_NO_PERMISSION` when writing to a read-only database, and `ERR_QUERY_FAILED` for other SQL errors (see `get_last_error_message()`).

### get_changes

`int` **get_changes**() const

Returns the number of rows inserted, changed or deleted by the last `INSERT`, `UPDATE` or `DELETE` statement.

### get_last_error

`Error` **get_last_error**() const

Returns the result of the last operation on this database or on one of its statements, `OK` if it succeeded.

### get_last_error_message

`String` **get_last_error_message**() const

Returns the message of the last failed operation, for example `near "SELEC": syntax error`. Empty if the last operation succeeded.

### get_last_insert_rowid

`int` **get_last_insert_rowid**() const

Returns the `rowid` of the last row inserted through this connection, or `0` if no row was inserted. For a table with an `INTEGER PRIMARY KEY` column, this is the value of that column.

### get_open_mode

`SQLiteDatabase.OpenMode` **get_open_mode**() const

Returns the mode the database was opened with.

### get_path

`String` **get_path**() const

Returns the path the database was opened with, or an empty string if it is not open.

### is_in_transaction

`bool` **is_in_transaction**() const

Returns `true` while a transaction started with `begin_transaction()` (or `BEGIN`) is active.

### is_open

`bool` **is_open**() const

Returns `true` if the database is open.

### open

`Error` **open**(path: `String`, mode: `SQLiteDatabase.OpenMode` = `2`)

Opens the database at `path`, closing a database that is already open. `path` can be any path `FileAccess` can open, such as `user://save.db` or `res://data/items.db`.

Returns `ERR_FILE_NOT_FOUND` if the file does not exist and `mode` is not `OPEN_MODE_CREATE`, `ERR_FILE_NO_PERMISSION` for a writable mode on a `res://` path, `ERR_FILE_CORRUPT` if the file is not an SQLite database, and `ERR_FILE_CANT_OPEN` if the file can't be opened.

### prepare

`SQLiteStatement` **prepare**(sql: `String`)

Compiles the first statement of `sql` into an `SQLiteStatement` that can be bound and run many times. Returns `null` on failure; see `get_last_error()` and `get_last_error_message()`.

### query

`Array[Dictionary]` **query**(sql: `String`, params: `Variant` = `null`)

Runs `sql` like `execute()` and returns its result rows. Each row is a `Dictionary` that maps column names to values. If `sql` contains several statements, the rows of all of them are returned. Returns an empty array on failure; check `get_last_error()` to tell a failure from an empty result. C#: `Godot.Collections.Array<Godot.Collections.Dictionary>`.

### rollback

`Error` **rollback**()

Discards the changes of the current transaction (`ROLLBACK`). Returns `ERR_QUERY_FAILED` if no transaction is active.
