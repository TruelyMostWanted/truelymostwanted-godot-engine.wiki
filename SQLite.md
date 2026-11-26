# SQLite

`SQLiteDatabase` opens an SQLite 3 database file and runs SQL on it: save games, inventories, caches, search indexes. `SQLiteStatement` is a prepared statement that is bound and run many times. All file access goes through `FileAccess`, so databases work in `user://`, in absolute paths, read-only in `res://` and in PCK files, and on the Web.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Open or create a database](#open-or-create-a-database)<br>
3\. [Execute SQL with parameters](#execute-sql-with-parameters)<br>
4\. [Read rows](#read-rows)<br>
5\. [Prepared statements](#prepared-statements)<br>
6\. [Transactions](#transactions)<br>
7\. [Databases in res:// and PCK files](#databases-in-res-and-pck-files)<br>
8\. [Reference](#reference)<br>
9\. [Platforms](#platforms)<br>
10\. [Limitations](#limitations)
<!-- /toc -->

## How it works

`execute()` runs SQL and discards rows, `query()` returns the rows as an `Array` of `Dictionary` (column name to value). Parameters are an `Array` for positional placeholders (`?`, `?1`) or a `Dictionary` for named placeholders (`:name`, `@name`, `$name`, keys written without the prefix).

| Variant | SQLite |
|---|---|
| `null` | NULL |
| `bool`, `int` | INTEGER |
| `float` | REAL |
| `String`, `StringName` | TEXT |
| `PackedByteArray` | BLOB |

Other types are rejected with `ERR_INVALID_PARAMETER`. Results come back as `int`, `float`, `String`, `PackedByteArray` or `null`. Methods return an `Error`; `get_last_error_message()` has the details (SQL errors are not printed). The build includes FTS5 full-text search, the JSON functions and the math functions. Foreign keys are on by default.

Full API: [SQLiteDatabase](Class-SQLiteDatabase), [SQLiteStatement](Class-SQLiteStatement).

## Open or create a database

**GDScript**
```gdscript
var db := SQLiteDatabase.new()
if db.open("user://save.db") != OK: # Creates the file if missing.
	push_error(db.get_last_error_message())
	return
# Existing file only: db.open("user://save.db", SQLiteDatabase.OPEN_MODE_READ_WRITE)
db.close()
```

**C#**
```csharp
var db = new SQLiteDatabase();
if (db.Open("user://save.db") != Error.Ok) // Creates the file if missing.
{
    GD.PushError(db.GetLastErrorMessage());
    return;
}
// Existing file only: db.Open("user://save.db", SQLiteDatabase.OpenMode.ReadWrite);
db.Close();
```

**C++ (GDExtension)**
```cpp
Ref<SQLiteDatabase> db;
db.instantiate();
if (db->open("user://save.db") != OK) { // Creates the file if missing.
	UtilityFunctions::push_error(db->get_last_error_message());
	return;
}
db->close();
```

`open()` returns `ERR_FILE_NOT_FOUND` for a missing file in a mode other than `OPEN_MODE_CREATE`, `ERR_FILE_CORRUPT` if the file is not an SQLite database. The database is also closed when the object is freed.

## Execute SQL with parameters

**GDScript**
```gdscript
db.execute("CREATE TABLE IF NOT EXISTS scores (name TEXT, points INTEGER);")
db.execute("INSERT INTO scores VALUES (?, ?);", ["Ada", 120])
db.execute("INSERT INTO scores VALUES (:name, :points);", { "name": "Bob", "points": 80 })
print(db.get_changes(), " ", db.get_last_insert_rowid())
```

**C#**
```csharp
db.Execute("CREATE TABLE IF NOT EXISTS scores (name TEXT, points INTEGER);");
db.Execute("INSERT INTO scores VALUES (?, ?);", new Godot.Collections.Array { "Ada", 120 });
db.Execute("INSERT INTO scores VALUES (:name, :points);",
    new Godot.Collections.Dictionary { { "name", "Bob" }, { "points", 80 } });
GD.Print(db.GetChanges(), " ", db.GetLastInsertRowid());
```

**C++ (GDExtension)**
```cpp
db->execute("CREATE TABLE IF NOT EXISTS scores (name TEXT, points INTEGER);");
Array row;
row.push_back("Ada");
row.push_back(120);
db->execute("INSERT INTO scores VALUES (?, ?);", row);
Dictionary named;
named["name"] = "Bob";
named["points"] = 80;
db->execute("INSERT INTO scores VALUES (:name, :points);", named);
```

Always pass values as parameters, never build SQL from text. A wrong number of parameters returns `ERR_INVALID_PARAMETER`, an SQL error `ERR_QUERY_FAILED`.

## Read rows

**GDScript**
```gdscript
for row in db.query("SELECT name, points FROM scores WHERE points > :min;", { "min": 100 }):
	print(row.name, ": ", row.points)
if db.get_last_error() != OK:
	print(db.get_last_error_message()) # query() returns [] on failure.
```

**C#**
```csharp
var rows = db.Query("SELECT name, points FROM scores WHERE points > :min;",
    new Godot.Collections.Dictionary { { "min", 100 } });
foreach (var row in rows)
    GD.Print(row["name"], ": ", row["points"]);
if (db.GetLastError() != Error.Ok)
    GD.Print(db.GetLastErrorMessage());
```

**C++ (GDExtension)**
```cpp
Dictionary params;
params["min"] = 100;
Array rows = db->query("SELECT name, points FROM scores WHERE points > :min;", params);
for (int i = 0; i < rows.size(); i++) {
	Dictionary row = rows[i];
	UtilityFunctions::print(row["name"], ": ", row["points"]);
}
```

## Prepared statements

**GDScript**
```gdscript
var insert := db.prepare("INSERT INTO scores VALUES (?1, ?2);")
for entry in entries:
	insert.bind_text(1, entry.name) # Parameters start at 1.
	insert.bind_int(2, entry.points)
	insert.step()
	insert.reset() # Bound values stay; clear_bindings() sets them to NULL.

var select := db.prepare("SELECT name, points FROM scores;")
while select.step() == SQLiteStatement.STEP_RESULT_ROW:
	print(select.get_column_text(0), " ", select.get_column_int(1)) # Columns start at 0.
```

**C#**
```csharp
SQLiteStatement insert = db.Prepare("INSERT INTO scores VALUES (?1, ?2);");
foreach (var entry in entries)
{
    insert.BindText(1, entry.Name);
    insert.BindInt(2, entry.Points);
    insert.Step();
    insert.Reset();
}

SQLiteStatement select = db.Prepare("SELECT name, points FROM scores;");
while (select.Step() == SQLiteStatement.StepResult.Row)
    GD.Print(select.GetColumnText(0), " ", select.GetColumnInt(1));
```

**C++ (GDExtension)**
```cpp
Ref<SQLiteStatement> select = db->prepare("SELECT name, points FROM scores;");
while (select->step() == SQLiteStatement::STEP_RESULT_ROW) {
	UtilityFunctions::print(select->get_column_text(0), " ", select->get_column_int(1));
}
```

`prepare()` compiles the first statement of the SQL and returns `null` on failure. `get_column_type()` returns the type of the value in the current row (it can change from row to row), `get_row()` the current row as a `Dictionary`.

## Transactions

Writing many rows in one transaction is much faster than one by one, and `rollback()` discards a failed batch.

**GDScript**
```gdscript
db.begin_transaction()
for i in 1000:
	db.execute("INSERT INTO scores VALUES (?, ?);", ["p%d" % i, i])
if db.commit() != OK:
	db.rollback()
```

**C#**
```csharp
db.BeginTransaction();
for (int i = 0; i < 1000; i++)
    db.Execute("INSERT INTO scores VALUES (?, ?);", new Godot.Collections.Array { "p" + i, i });
if (db.Commit() != Error.Ok)
    db.Rollback();
```

**C++ (GDExtension)**
```cpp
db->begin_transaction();
for (int i = 0; i < 1000; i++) {
	Array row;
	row.push_back(String("p") + String::num_int64(i));
	row.push_back(i);
	db->execute("INSERT INTO scores VALUES (?, ?);", row);
}
if (db->commit() != OK) {
	db->rollback();
}
```

`is_in_transaction()` tells whether one is active. `commit()` and `rollback()` without a transaction return `ERR_QUERY_FAILED`.

## Databases in res:// and PCK files

A database in `res://` or in an exported PCK is read-only, also in the editor. Open it with `OPEN_MODE_READ_ONLY`; a writable mode returns `ERR_FILE_NO_PERMISSION`, and so does an `INSERT` on a read-only database. To modify a shipped database, copy it to `user://` first. Add `*.db` to the export filter so the file is exported.

**GDScript**
```gdscript
DirAccess.copy_absolute("res://data/items.db", "user://items.db")
var db := SQLiteDatabase.new()
db.open("user://items.db")
```

**C#**
```csharp
DirAccess.CopyAbsolute("res://data/items.db", "user://items.db");
var db = new SQLiteDatabase();
db.Open("user://items.db");
```

**C++ (GDExtension)**
```cpp
DirAccess::copy_absolute("res://data/items.db", "user://items.db");
Ref<SQLiteDatabase> db;
db.instantiate();
db->open("user://items.db");
```

## Reference

| Call | Does |
|---|---|
| `open(path, mode)` / `close()` | Opens (default: read-write, create) or closes the file. |
| `execute(sql, params)` | Runs SQL, discards rows. |
| `query(sql, params)` | Runs SQL, returns rows as `Array[Dictionary]`. |
| `prepare(sql)` | `SQLiteStatement` to bind and run many times. |
| `begin_transaction()`, `commit()`, `rollback()` | Transactions. |
| `get_last_insert_rowid()`, `get_changes()` | Result of the last write. |
| `get_last_error()`, `get_last_error_message()` | Details of the last failure. |

## Platforms

All platforms. On the Web the rollback journal is kept in memory and the file in `user://` is written to IndexedDB on every commit, so group writes in transactions. The default Web template is single-threaded. To build without the module: `module_sqlite_enabled=no`.

## Limitations

- No write-ahead logging (WAL) and no `load_extension()`.
- No file locks: open each database file through one `SQLiteDatabase` at a time, and use one object from one thread at a time.
- `res://` and PCK databases are read-only.
- `SQLiteStatement` stops working when its database is closed.
- No editor inspector, row-to-resource mapping or encryption.

Issue: #252
