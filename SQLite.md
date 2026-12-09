# SQLite

`SQLiteDatabase` opens an SQLite 3 database file and runs SQL on it: save games, inventories, caches, search indexes. `SQLiteStatement` is a prepared statement that is bound and run many times. `.db` files are resources: load them, list their tables and columns, see them in the Inspector and edit their rows in the editor. All file access goes through `FileAccess`, so databases work in `user://`, in absolute paths, read-only in `res://` and in PCK files, and on the Web.

<!-- toc -->
**Contents**

1\. [Table overview in the editor](#table-overview-in-the-editor)<br>
2\. [Database dock](#database-dock)<br>
3\. [Database files as resources](#database-files-as-resources)<br>
4\. [Values and types](#values-and-types)<br>
5\. [Open or create a database](#open-or-create-a-database)<br>
6\. [Execute SQL with parameters](#execute-sql-with-parameters)<br>
7\. [Read rows](#read-rows)<br>
8\. [Prepared statements](#prepared-statements)<br>
9\. [Transactions](#transactions)<br>
10\. [Databases in res:// and PCK files](#databases-in-res-and-pck-files)<br>
11\. [Tables and columns](#tables-and-columns)<br>
12\. [Key column](#key-column)<br>
13\. [Reference](#reference)<br>
14\. [Further](#further)
<!-- /toc -->

## Table overview in the editor

Select a database file in the FileSystem dock: the Inspector shows its tables as `name (rows)`. Hover a row for the column list (type, `PRIMARY KEY`, `NOT NULL`, `DEFAULT`). The editor opens the file read-only and closes it right after reading, so the file is neither changed nor locked; The list follows the file system. For files over 16 MiB, rows are counted on demand: double-click the row. Double-click the file and the [Data Tables dock](Data-Docks#databases) opens by itself; pick a table in its side bar. The Inspector is a read-only preview without dock buttons.

![Inspector of a database file with its table overview](images/SQLite/sqlite-inspector.png)

## Database dock

Rows, tables and views are edited in the [Data Tables dock](Data-Docks#databases) in the bottom panel: pages of 200 rows, sorting and filtering, pending edits saved in one transaction, Create with SQL, Rename and Delete, and a read-only Query window. Double-click a database file to open it there.

![The Data Tables dock with the table items of items.db (3 rows, 2 columns); the Inspector shows "1 table, 8.00 KiB"](images/Database-Dock/database-dock.png)

The saved data is ordinary SQLite data, so a game reads it as usual:

**GDScript**
```gdscript
var db: SQLiteDatabase = load("res://sqlite/resources/items.db")
db.open()
print(db.query("SELECT name, price FROM items ORDER BY id;"))
```

**C#**
```csharp
var db = GD.Load<SQLiteDatabase>("res://sqlite/resources/items.db");
db.Open();
GD.Print(db.Query("SELECT name, price FROM items ORDER BY id;"));
```

**C++ (GDExtension)**
```cpp
Ref<SQLiteDatabase> db = ResourceLoader::get_singleton()->load("res://sqlite/resources/items.db");
db->open();
UtilityFunctions::print(db->query("SELECT name, price FROM items ORDER BY id;"));
```

## Database files as resources

Files ending in `.db`, `.sqlite`, `.sqlite3` or `.db3` load as an `SQLiteDatabase`. Loading only creates the object; `open()` without a path opens the loaded file, and a file in `res://` then always opens read-only. An `SQLiteDatabase` saves only with these four extensions, in the editor and in code; `.tres` and `.res` are refused ("File unrecognized"). A database saved as `.tres` or `.res` before 0.3.1 still loads: open it, then **Save As** `.db` and point its users to the new file. A database file can also be assigned to an exported property.

A new `SQLiteDatabase` (New Resource in the editor) saves only as `.db`, `.sqlite`, `.sqlite3` or `.db3`; `.tres` and `.res` are not offered and `ResourceSaver.save()` refuses them. Saving creates an empty database file; select that file (not the unsaved resource) in the [Data Tables dock](Data-Docks#databases) to create tables.

**GDScript**
```gdscript
@export var items_db: SQLiteDatabase # Drag a .db file from the FileSystem dock.

func _ready() -> void:
	var db: SQLiteDatabase = load("res://sqlite/resources/items.db")
	if db.open() != OK: # Read-only: res:// can't be written.
		push_error(db.get_last_error_message())
```

**C#**
```csharp
[Export] public SQLiteDatabase ItemsDb { get; set; }

public override void _Ready()
{
    var db = GD.Load<SQLiteDatabase>("res://sqlite/resources/items.db");
    if (db.Open() != Error.Ok) // Read-only: res:// can't be written.
        GD.PushError(db.GetLastErrorMessage());
}
```

**C++ (GDExtension)**
```cpp
Ref<SQLiteDatabase> db = ResourceLoader::get_singleton()->load("res://sqlite/resources/items.db");
if (db->open() != OK) { // Read-only: res:// can't be written.
	UtilityFunctions::push_error(db->get_last_error_message());
}
```

`load()` returns the same object for the same file while it is in use. For a second, independent connection, use `SQLiteDatabase.new()` and open the path. `resource_path` is the file the resource was loaded from; `get_database_path()` is the file of the open connection.

![Save Resource As of a SQLiteDatabase: only *.db, *.sqlite, *.sqlite3 and *.db3 are offered](images/SQLite/save-dialog-sqlite.png)

## Values and types

`execute()` runs SQL and discards rows, `query()` returns the rows as an `Array` of `Dictionary` (column name to value). Parameters are an `Array` for positional placeholders (`?`, `?1`) or a `Dictionary` for named placeholders (`:name`, `@name`, `$name`, keys written without the prefix).

| Variant | SQLite |
|---|---|
| `null` | NULL |
| `bool`, `int` | INTEGER |
| `float` | REAL |
| `String`, `StringName` | TEXT |
| `PackedByteArray` | BLOB |

Other types are rejected with `ERR_INVALID_PARAMETER`. Results come back as `int`, `float`, `String`, `PackedByteArray` or `null`. Methods return an `Error`; `get_last_error_message()` has the details (SQL errors are not printed). The build includes FTS5 full-text search, the JSON functions and the math functions. Foreign keys are on by default.

Full API: [SQLiteDatabase](Class-SQLiteDatabase), [SQLiteStatement](Class-SQLiteStatement), [SQLiteColumn](Class-SQLiteColumn).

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

`get_database_path()` returns the path of the open file. `open()` returns `ERR_FILE_NOT_FOUND` for a missing file in a mode other than `OPEN_MODE_CREATE`, `ERR_FILE_CORRUPT` if the file is not an SQLite database. The database is also closed when the object is freed.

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

A database in `res://` or in an exported PCK is read-only for scripts, also in the editor (the [Data Tables dock](Data-Docks#databases) can still change it). Open it with `OPEN_MODE_READ_ONLY`; a writable mode returns `ERR_FILE_NO_PERMISSION`, and so does an `INSERT` on a read-only database. To modify a shipped database, copy it to `user://` first. Database files are resources, so they are exported as they are (no import step, no export filter needed).

**GDScript**
```gdscript
DirAccess.copy_absolute("res://sqlite/resources/items.db", "user://items.db")
var db := SQLiteDatabase.new()
db.open("user://items.db")
```

**C#**
```csharp
DirAccess.CopyAbsolute("res://sqlite/resources/items.db", "user://items.db");
var db = new SQLiteDatabase();
db.Open("user://items.db");
```

**C++ (GDExtension)**
```cpp
DirAccess::copy_absolute("res://sqlite/resources/items.db", "user://items.db");
Ref<SQLiteDatabase> db;
db.instantiate();
db->open("user://items.db");
```

## Tables and columns

`get_table_names()` lists the tables, sorted by name: user tables and virtual tables (FTS5), without views, `sqlite_*` tables and FTS5 shadow tables. `get_columns()` returns an `SQLiteColumn` per column: `name`, `declared_type`, `affinity`, `not_null`, `default_value` (SQL text such as `'none'`, empty if there is none) and `primary_key_index` (position in the key, `0` if not part of it).

**GDScript**
```gdscript
for table in db.get_table_names():
	print(table, ": ", db.get_column_count(table), " columns, ", db.get_row_count(table), " rows")
	for column in db.get_columns(table):
		print("  ", column.name, " ", column.declared_type, " key: ", column.primary_key_index)
```

**C#**
```csharp
foreach (string table in db.GetTableNames())
{
    GD.Print(table, ": ", db.GetColumnCount(table), " columns, ", db.GetRowCount(table), " rows");
    foreach (SQLiteColumn column in db.GetColumns(table))
        GD.Print("  ", column.Name, " ", column.DeclaredType, " key: ", column.PrimaryKeyIndex);
}
```

**C++ (GDExtension)**
```cpp
for (const String &table : db->get_table_names()) {
	UtilityFunctions::print(table, ": ", db->get_column_count(table), " columns, ", db->get_row_count(table), " rows");
	TypedArray<SQLiteColumn> columns = db->get_columns(table);
	for (int i = 0; i < columns.size(); i++) {
		Ref<SQLiteColumn> column = columns[i];
		UtilityFunctions::print("  ", column->get_name(), " ", column->get_declared_type());
	}
}
```

Table names are plain names (no `main.` prefix) and are matched without case, like SQLite does. They are bound as parameters or quoted, never pasted into SQL. An unknown table returns an empty result or `-1` and sets `get_last_error()` to `ERR_DOES_NOT_EXIST`; `has_table()` checks first. `get_row_count()` runs `SELECT COUNT(*)`, which reads the whole table.

| Affinity | Declared type contains | Examples |
|---|---|---|
| `AFFINITY_INTEGER` | `INT` | `INTEGER`, `BIGINT` |
| `AFFINITY_TEXT` | `CHAR`, `CLOB`, `TEXT` | `VARCHAR(40)`, `TEXT` |
| `AFFINITY_BLOB` | `BLOB`, or no type | `BLOB` |
| `AFFINITY_REAL` | `REAL`, `FLOA`, `DOUB` | `REAL`, `DOUBLE` |
| `AFFINITY_NUMERIC` | anything else | `NUMERIC`, `DECIMAL`, `BOOLEAN`, `DATE` |

The rules apply from top to bottom. In C# the enum is `SQLiteColumn.AffinityEnum`, because the property `Affinity` has the same name.

## Key column

A keyed table is written `WITHOUT ROWID`, so its key is the primary key: an integer key reads back as a key and not as a row number. A `TEXT` primary key or the single key of a `WITHOUT ROWID` table is the key column; an `INTEGER PRIMARY KEY` of a rowid table stays a normal column.

See [Data Tables: Key types per format](Data-Tables#key-types-per-format).

## Reference

| Call | Does |
|---|---|
| `open(path, mode)` / `close()` | Opens (default: read-write, create; no path: the loaded file) or closes the file. |
| `get_database_path()` | Path of the open file. |
| `execute(sql, params)` | Runs SQL, discards rows. |
| `query(sql, params)` | Runs SQL, returns rows as `Array[Dictionary]`. |
| `prepare(sql)` | `SQLiteStatement` to bind and run many times. |
| `begin_transaction()`, `commit()`, `rollback()` | Transactions. |
| `get_last_insert_rowid()`, `get_changes()` | Result of the last write. |
| `get_last_error()`, `get_last_error_message()` | Details of the last failure. |
| `get_table_names()`, `has_table(table)` | Tables of the database. |
| `get_columns(table)`, `get_column_names(table)`, `get_column_count(table)` | Columns of a table (`SQLiteColumn`). |
| `get_row_count(table)` | Number of rows (`COUNT(*)`). |

## Further

- **Limits:** No write-ahead logging (WAL) and no `load_extension()`. No file locks: open each database file through one `SQLiteDatabase` at a time, and use one object from one thread at a time. `res://` and PCK databases are read-only at runtime; the Data Tables dock edits them in the editor only. `SQLiteStatement` stops working when its database is closed. The Database dock can't load BLOBs from files. No row-to-resource mapping or encryption.
- **Platforms:** All platforms, including the schema API and loading `.db` files as resources. The table overview and the Data Tables dock are editor only; on the Web editor, the dock can't write project files. On the Web the rollback journal is kept in memory and the file in `user://` is written to IndexedDB on every commit, so group writes in transactions. The default Web template is single-threaded. To build without the module: `module_sqlite_enabled=no`.
- **Related:** [CSV](CSV) (tables edited in a spreadsheet, with the Data Tables dock), [Data Schemas](Data-Schemas), [Path Prefixes](Path-Prefixes), [PCK Packages](PCK-Packages).
- Class reference: [SQLiteDatabase](Class-SQLiteDatabase), [SQLiteStatement](Class-SQLiteStatement), [SQLiteColumn](Class-SQLiteColumn).
- Test project: [`sqlite`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/sqlite)

Issues: #252, #292, #293, #437
