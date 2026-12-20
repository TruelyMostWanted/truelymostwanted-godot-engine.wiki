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
6\. [Limits](#limits)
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
