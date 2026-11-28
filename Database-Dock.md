# Database Dock

The **Database** dock edits SQLite database files (`.db`, `.sqlite`, `.sqlite3`, `.db3`) in the bottom panel: the open databases with their tables and views on the left, the rows of the selected table on the right. Edits stay pending until **Save** writes them in one transaction, so a failing row never leaves a half-written file. The Inspector stays the quick view ([table overview](SQLite#table-overview-in-the-editor)); the dock is the place for real editing, schema changes and read-only queries. It replaces the table editor window of earlier versions.

The examples use `database-dock/resources/shop.db` of the [test project](https://github.com/TruelyMostWanted/godot-custom-build-project/tree/main/godot-project/database-dock):

```sql
CREATE TABLE items (id INTEGER PRIMARY KEY, name TEXT NOT NULL, price REAL DEFAULT 1.0);
CREATE TABLE tags (item_id INTEGER, tag TEXT);
CREATE VIEW cheap_items AS SELECT name, price FROM items WHERE price < 5;
```

<!-- toc -->
**Contents**

1\. [Open the dock](#open-the-dock)<br>
2\. [Side bar: databases, tables and views](#side-bar-databases-tables-and-views)<br>
3\. [Rows](#rows)<br>
4\. [Save, Revert and undo](#save-revert-and-undo)<br>
5\. [Table menu: open, create, edit, rename, delete](#table-menu-open-create-edit-rename-delete)<br>
6\. [Query](#query)<br>
7\. [Keyboard](#keyboard)<br>
8\. [The same data from code](#the-same-data-from-code)<br>
9\. [Platforms](#platforms)<br>
10\. [Further](#further)
<!-- /toc -->

## Open the dock

- Double-click `shop.db` in the **FileSystem** dock: the **Database** tab opens by itself in the bottom panel with the file in its side bar.
- Or select the file and use the edit button next to a table in the Inspector to open that table.
- Or use **Table > Open Database...** in the dock and pick any database file, also outside the project (files in the project are shown as `res://` paths).

![The editor with the Inspector's table overview of shop.db and the Database dock below with items selected](images/Database-Dock/database-dock.png)

The dock keeps the databases it has open when other files are selected; **Toggle Database Dock** (`bottom_panels/toggle_database_bottom_panel`) in the bottom panel shortcuts reopens it.

## Side bar: databases, tables and views

- **`shop.db`**: An open database file; the tooltip shows its path. The **x** button closes it; with pending edits it asks **Save**, **Discard** or **Cancel**.
- **`items` (grid icon)**: A table: click it to see its rows.
- **`cheap_items` (eye icon)**: A view: its rows are shown read-only.
- **`(*)`**: The database or table has edits that are not saved yet.

Several databases can be open at once; each keeps its own pending edits and undo history. Tables and views come in name order. A file or folder removed or moved in the FileSystem dock is closed or follows the move, with its pending edits and undo history. A file that disappears outside the editor (another tool, a checkout) stays in the side bar in red (`File not found`) with its edits until you close it. The lists are read again when the file system changes; **Table > Refresh** does it at once.

## Rows

The table shows 200 rows per page (**Previous**, **Next**, `Page 1 of 3, 512 rows`), so large tables stay fast: only one page is read from the file. Click a column title to sort by it (again: descending); hover it for the declared type. The filter field shows only rows where any column contains the text. Columns keep a minimum width; scroll sideways for wide tables.

- **Edit a cell**: Double-click it (or select and press **Enter**), type, **Enter**.
- **Insert a row**: **Values > Insert Row**. The new row is shown first; cells left at `DEFAULT` get the column default on Save.
- **Delete rows**: Select them (**Ctrl**/**Shift** for several), **Values > Delete Rows** or **Delete**. Rows are marked and deleted on Save; deleting a marked row again unmarks it.
- **Set NULL**: Select a cell, **Values > Set NULL**.

Changed cells, new rows and rows marked for deletion are highlighted. Values follow the column affinity: `INTEGER` and `NUMERIC` columns store whole numbers as integers, `REAL` columns store numbers as floats, anything else is stored as text, as SQLite does. Empty text in an `INTEGER`, `REAL` or `NUMERIC` column stores `NULL`. BLOB cells show their size (the page never loads BLOB data) and can only be set to `NULL`. `NULL` and `DEFAULT` cells are dimmed and in italics, so the text "NULL" looks different. Rows are identified by their primary key, or by `rowid` in tables without one, so edits stay attached to their rows across pages, sorting and filters; the key also breaks ties when sorting, so pages never repeat or skip rows. The filter matches `%` and `_` literally. In tables where rows share a `NULL` primary key (rowid tables allow it), an edit changes all of them.

## Save, Revert and undo

- **Save** (or **Ctrl+S** in the table) writes the pending edits of every table of the selected database in **one transaction**. The status line says `Saved.`; the `(*)` markers go away and the Inspector's row counts are updated.
- Foreign keys are checked at the end of the transaction, so the order of the tables doesn't matter. If the file was changed outside the editor since the dock read it, the status line says so after saving.
- If SQLite rejects a row (`NOT NULL`, `UNIQUE` or primary key, a wrong type in a `STRICT` table, a foreign key), nothing is written. The dock selects the table of the row, marks the row red with SQLite's message (`Not saved: NOT NULL constraint failed: items.name`), and keeps the edits so you can fix them.
- **Revert** drops the pending edits of the database. It is an undo step itself: **Ctrl+Z** brings them back.
- **Ctrl+Z** / **Ctrl+Y** (or **Values > Undo**, **Redo**) undo and redo each edit of the selected database; undo shows the table it changes. Saving clears the history.
- Quitting the editor with pending edits asks to save them; if saving fails, the dock shows why and the editor asks again.

Databases in `res://` can be edited in the editor only: the editor writes the project file directly; exported games read them read-only. A game started from the editor keeps reading the old data until it is restarted: the status line reminds you after a save.

## Table menu: open, create, edit, rename, delete

- **Open Database...**: Picks a database file in a file dialog and opens it in the side bar.
- **Create with SQL...**: Opens an SQL field with a `CREATE TABLE` template. **Run** executes any SQL in one transaction (`CREATE TABLE`, `CREATE VIEW`, `CREATE INDEX`, `ALTER TABLE ... ADD COLUMN`, several statements); on an error the dialog stays open with SQLite's message and nothing is changed. Leave out `BEGIN`, `COMMIT` and `ROLLBACK`: a script that ends the transaction itself writes everything before that, and the dock says so. It runs only when the database has no pending edits. The new table or view is selected.
- **Edit Table...**: Lists the columns: **Name**, **Type** (declared type), **Not Null**, **Default** (SQL: `'text'`, `1.5`, `NULL`, `CURRENT_TIMESTAMP`) and **Primary Key**, with **Add Column**, **Remove Column**, **Move Up** and **Move Down**. **Apply** writes the change in one transaction. Renames, removed columns and new columns at the end use `ALTER TABLE`, which keeps everything else of the table. Other changes (type, NOT NULL, default, primary key, order) rebuild the table with [SQLite's copy procedure](https://sqlite.org/lang_altertable.html#otheralter): rows, row ids, indexes and triggers are kept, foreign keys of other tables are checked; `UNIQUE`, `CHECK`, `FOREIGN KEY` and `COLLATE` clauses of the table itself are not kept then (add them with Create with SQL). If SQLite rejects the change (for example a new NOT NULL column without a default in a table with rows), nothing changes and the dialog says why.
- **Add Column...**: The same dialog with a new column at the end, its name ready to type.
- **Rename...**: `ALTER TABLE ... RENAME TO ...` for the selected table (SQLite can't rename views).
- **Delete...**: `DROP TABLE` or `DROP VIEW` after a confirmation.
- **Refresh**: Reads the tables, views, columns and the page again.

Schema changes are written at once; they are not pending edits and can't be undone, and they clear the undo history of the database. Edit Table, Add Column, Rename and Delete ask to save or revert the table's pending edits first.

## Query

**Query...** opens an SQL field for the selected database, prefilled with `SELECT * FROM "items" LIMIT 100;` for the selected table. **Run** (or **Ctrl+Enter**) shows the result in a table (the first 1000 rows) and the row count. The query runs on a **read-only** connection: SQLite refuses every write (`attempt to write a readonly database`), whatever the SQL is.

## Keyboard

- **Enter, double-click**: Edit the selected cell
- **Delete**: Mark the selected rows for deletion (or unmark them)
- **Ctrl+N**: Insert a row
- **Ctrl+F**: Go to the filter field
- **Ctrl+S**: Save the database
- **Ctrl+Z, Ctrl+Y / Ctrl+Shift+Z**: Undo, redo
- **Arrow keys, Tab**: Move between rows and cells

## The same data from code

A game reads what the dock saved with the [SQLite](SQLite) API. To write like **Save**, put all changes in one transaction.

**GDScript**

```gdscript
# Read the rows you edited in the dock.
var shop := SQLiteDatabase.new()
shop.open("res://database-dock/resources/shop.db", SQLiteDatabase.OPEN_MODE_READ_ONLY)
print(shop.query("SELECT name, price FROM items ORDER BY id;"))

# Read a view.
print(shop.query("SELECT name FROM cheap_items ORDER BY name;"))
shop.close()

# Write like Save: all edits in one transaction.
DirAccess.copy_absolute("res://database-dock/resources/shop.db", "user://shop_save.db")
var save := SQLiteDatabase.new()
save.open("user://shop_save.db")
save.begin_transaction()
save.execute("UPDATE items SET price = ? WHERE id = ?;", [0.75, 1])
save.execute("INSERT INTO items (name) VALUES (?);", ["Bread"])
if save.commit() != OK:
	save.rollback()
save.close()
```

**C#**

```csharp
// Read the rows you edited in the dock.
var shop = new SQLiteDatabase();
shop.Open("res://database-dock/resources/shop.db", SQLiteDatabase.OpenMode.ReadOnly);
GD.Print(shop.Query("SELECT name, price FROM items ORDER BY id;"));

// Read a view.
GD.Print(shop.Query("SELECT name FROM cheap_items ORDER BY name;"));
shop.Close();

// Write like Save: all edits in one transaction.
DirAccess.CopyAbsolute("res://database-dock/resources/shop.db", "user://shop_save.db");
var save = new SQLiteDatabase();
save.Open("user://shop_save.db");
save.BeginTransaction();
save.Execute("UPDATE items SET price = ? WHERE id = ?;", new Godot.Collections.Array { 0.75, 1 });
save.Execute("INSERT INTO items (name) VALUES (?);", new Godot.Collections.Array { "Bread" });
if (save.Commit() != Error.Ok)
{
    save.Rollback();
}
save.Close();
```

**C++ (GDExtension)**

```cpp
Ref<SQLiteDatabase> shop;
shop.instantiate();
shop->open("res://database-dock/resources/shop.db", SQLiteDatabase::OPEN_MODE_READ_ONLY);
UtilityFunctions::print(shop->query("SELECT name, price FROM items ORDER BY id;"));
UtilityFunctions::print(shop->query("SELECT name FROM cheap_items ORDER BY name;"));
shop->close();

DirAccess::copy_absolute("res://database-dock/resources/shop.db", "user://shop_save.db");
Ref<SQLiteDatabase> save;
save.instantiate();
save->open("user://shop_save.db");
save->begin_transaction();
save->execute("UPDATE items SET price = ? WHERE id = ?;", Array::make(0.75, 1));
save->execute("INSERT INTO items (name) VALUES (?);", Array::make("Bread"));
if (save->commit() != OK) {
	save->rollback();
}
save->close();
```

## Platforms

The dock is part of the editor: Windows, Linux, macOS and the Android editor. It uses no threads and opens a short-lived connection per action, so the file is never locked between actions. On the Web editor the dock reads databases; like the table editor before it, it can't write project files there. Exported games are not affected; they read the databases with the [SQLite](SQLite) API on every platform, including the Web.

## Further

- [SQLite](SQLite): the module, SQL, transactions, the table overview in the Inspector.
- [Class-SQLiteDatabase](Class-SQLiteDatabase), [Class-SQLiteStatement](Class-SQLiteStatement), [Class-SQLiteColumn](Class-SQLiteColumn): every method.
- [INI Dock](INI-Dock), [CSV](CSV): the docks for INI and CSV files.

Issue: #437
