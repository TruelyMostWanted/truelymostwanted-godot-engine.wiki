# SQLite Database Dock

> [!IMPORTANT]
> **VERSION:** [0.3.3](Whats-New-0.3.3)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#810](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/810) [!906](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/906)

You have a `game.db` with items and players and want to look into it, fix a row, or run a query, without leaving the editor. Version 0.3.3, issue [#877](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/877).

<!-- toc -->
**Contents**

1\. [Open a database](#open-a-database)<br>
2\. [New Table](#new-table)<br>
3\. [Rows tab](#rows-tab)<br>
4\. [Columns tab](#columns-tab)<br>
5\. [Query tab](#query-tab)<br>
6\. [Limits](#limits)<br>
7\. [Planned changes](#planned-changes)<br>
&emsp;7.1\. [Change a column and keep the rules](#change-a-column-and-keep-the-rules)<br>
&emsp;7.2\. [Delete a column that a rule uses](#delete-a-column-that-a-rule-uses)<br>
&emsp;7.3\. [When the dock refuses](#when-the-dock-refuses)<br>
&emsp;7.4\. [Duplicate a table](#duplicate-a-table)<br>
&emsp;7.5\. [Check a rule from a script](#check-a-rule-from-a-script)
<!-- /toc -->

## Open a database

1. Double-click a `.db` or `.sqlite` file in the FileSystem dock, or press **+** (create) or **Open...** in the dock.
2. The left side has two lists: **Databases** and **Tables**. The right side has three tabs: **Rows**, **Columns**, **Query**.

![Databases and tables](images/SQLite-Database-Dock/sqlite-dock-user.png)

A new database with no tables offers to create the first one.

![Empty database](images/SQLite-Database-Dock/sqlite-dock-empty.png)

## New Table

Fields: **Database**, **Table name**, **Columns from** (Empty, DataLayout file, Class, Entries) and a column table (Name, Type, Key, Not empty, Default). **+ Column** and **Delete** change the table. The button stays off until the name is valid; a hint says what is missing.

![New Table](images/SQLite-Database-Dock/sqlite-new-table.png)

## Rows tab

1. Select a table. Its rows show in a grid.
2. Edit a cell, or add and delete rows. Changes are pending (a counter shows how many). Undo works per operation.
3. Press save to write all pending rows.

![Rows](images/SQLite-Database-Dock/sqlite-dock-rows.png)

![Rows, start](images/SQLite-Database-Dock/sqlite-dock-rows-start.png)

![Pending rows](images/SQLite-Database-Dock/sqlite-rows-pending.png)

![After save](images/SQLite-Database-Dock/sqlite-dock-rows-after-save.png)

## Columns tab

Add, rename, retype or delete columns. A change that rebuilds the table says what it costs, and unsaved rows are settled first.

![Columns](images/SQLite-Database-Dock/sqlite-dock-columns.png)

![Rebuild warning](images/SQLite-Database-Dock/sqlite-prompts.png)

![Unsaved rows question](images/SQLite-Database-Dock/sqlite-prompts-2.png)

## Query tab

1. Type SQL. Press **Run**.
2. Statements that change data ask first. `BEGIN` and `COMMIT` are respected.
3. **History** brings back earlier statements.

![Query](images/SQLite-Database-Dock/sqlite-dock-query.png)

![BEGIN and COMMIT](images/SQLite-Database-Dock/sqlite-dock-query-begin-commit.png)

## Limits

- Databases in `res://` are read-only in the engine (the pack file system): the dock shows them read-only, and New Table refuses `res://` with a hint. Use `user://` to write.

## Planned changes

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟡 Planned<br>
> **FEATURE:** [#1617](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1617)

A change in the **Columns** tab keeps the rules of the table. The example is this table:

```sql
CREATE TABLE swords (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    name TEXT NOT NULL,
    price REAL DEFAULT 0 CHECK (price >= 0),
    shop_id INTEGER REFERENCES shops(id) ON DELETE CASCADE,
    UNIQUE (name, shop_id)
);
CREATE INDEX swords_shop ON swords (shop_id);
```

### Change a column and keep the rules

1. Select `price` and press the up arrow.
2. The dock asks. "All rules stay." means that every rule, index and trigger is still there afterwards.
3. Press **Rebuild Table**. **Cancel** changes nothing.

![The question with All rules stay](images/Table-Rules/all-rules-stay.png)

- The same question comes for a new key, not empty or default.
- **Change Type...** shows it in its own dialog. `AUTOINCREMENT` needs one `INTEGER` key, so it cannot stay when `id` becomes `TEXT`.

![Change Type names AUTOINCREMENT](images/Table-Rules/change-type.png)

- Comments inside the `CREATE TABLE` are lost. The list names them.

### Delete a column that a rule uses

1. Select `shop_id` and press **Delete**.
2. The list shows every rule, index and trigger of the table that uses the column.
3. **Delete Column** removes the column and everything in the list. All other rules stay.

![The list of rules that go with shop_id](images/Table-Rules/delete-column.png)

### When the dock refuses

- **Another part of the database needs the column**, for example a view. Change or delete that part in the **Query** tab first.

![A view and a trigger use price](images/Table-Rules/column-in-use.png)

- **The dock does not understand the table**, for example a full-text search table. Use the **Query** tab for it.

![A virtual table is refused](images/Table-Rules/not-understood.png)

- **The structure changed while the question was open**, for example because the game added a table. Start the change again.

### Duplicate a table

**Duplicate** copies the rows, rules, indexes and triggers. A foreign key of the table to itself points to the copy.

### Check a rule from a script

After moving `price`, a negative price is still refused.

**GDScript**
```gdscript
var db := SQLiteDatabase.new()
db.open("user://game.db")
if db.execute("INSERT INTO swords (name, price) VALUES ('Dawn', -5);") != OK:
	print(db.get_last_error_message()) # Names the CHECK rule.
db.close()
```

**C#**
```csharp
var db = new SQLiteDatabase();
db.Open(path: "user://game.db");
if (db.Execute(sql: "INSERT INTO swords (name, price) VALUES ('Dawn', -5);") != Error.Ok)
{
    GD.Print(db.GetLastErrorMessage()); // Names the CHECK rule.
}
db.Close();
```

<!-- chapter 3: screenshots of the running dock replace the mockups -->
