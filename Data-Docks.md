# Data docks

Edit the data files of a project in the editor. There are three data docks:

- **Data Tree**: the structures of JSON, YAML, TOML, INI, XML and path CSV files as a tree. Planned in #456, not built yet.
- **Data Tables**: every table, as a grid: CSV, JSON, YAML, TOML, INI and XML files, translation CSVs and localization catalogs.
- **Database**: SQLite databases.

Data Tables and Database show their data in the same virtualized table control, so a file with 100,000 rows scrolls as fast as one with ten, and both have the same keys, toolbar and colors.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Open a file](#open-a-file)<br>
3\. [Edit cells, rows and columns](#edit-cells-rows-and-columns)<br>
4\. [Search and filter](#search-and-filter)<br>
5\. [Undo, redo and save](#undo-redo-and-save)<br>
6\. [The Script tab stays in sync](#the-script-tab-stays-in-sync)<br>
7\. [Marked cells](#marked-cells)<br>
8\. [Translations](#translations)<br>
9\. [Databases](#databases)<br>
10\. [How each file becomes a table](#how-each-file-becomes-a-table)<br>
11\. [Platforms](#platforms)<br>
12\. [Limitations](#limitations)
<!-- /toc -->

## How it works

Each table dock shows a table of the file you opened. The table reads and writes the file's own data, so nothing is copied: an edit lands in the file's resource right away, and Save writes it to disk. Each file (each database) has its own undo history, so undo in a dock never undoes an edit of another file or of the scene.

The docks are editor features. There is no scripting API to learn: the same file formats and the [DataTable](Class-DataTable) model are available to games and tools at runtime.

![The Data Tables dock with a JSON file](images/Data-Docks/dataset.png)

## Open a file

There are no "Open in ..." buttons: selecting a file shows the fitting dock.

| File | Opens in | On double-click |
|---|---|---|
| CSV with data | Data Tables | yes |
| JSON, YAML, TOML with an array of records that share a key | Data Tables | yes |
| XML with at least two elements of one tag | Data Tables | yes |
| INI | INI dock; Data Tables with **Open in Data Tables Dock** in the FileSystem context menu | - |
| Translation CSV, localization catalog | Data Tables | yes |
| SQLite database (`.db`, `.sqlite`, `.sqlite3`, `.db3`) | Database | yes |

Files larger than 4 MiB open as text on double-click. A large CSV opened in the Data Tables dock is read-only and reads its rows on demand.

The Data Tables dock lists its open files in a side bar (middle-click closes a file). A file with several tables (two arrays in a JSON file, two XML tags, INI sections and an INI list) has a table picker in the toolbar.

## Edit cells, rows and columns

| Action | Keys and mouse |
|---|---|
| Edit a cell | double-click, Enter or F2; the editor fits the column type (number, check box, color, enum) |
| Insert a row | Insert, or the **+** button (below the selected cell; catalogs and databases add at the end) |
| Remove rows | Delete, or the trash button |
| Copy, paste | Ctrl+C, Ctrl+V (cells as tab-separated text, also to and from spreadsheets) |
| Sort | click a column title (only the view is sorted, not the file) |
| Column actions | right-click a column title: insert, rename, change type, remove |

Every edit is one undo action: a cell, a paste of many cells, a row, a column.

## Search and filter

Both table docks have a **Filter rows** field in their toolbar. Ctrl+F in the table jumps to it; the table then shows only the rows with a cell that contains the text, ignoring case. Next to the field, `2 / 40 rows` counts the shown rows.

| Type | Shows |
|---|---|
| `knight` | rows with "knight" (or "Knight") in any column |
| `hp: 5` | rows whose `hp` column contains "5"; the part before the colon must be a column name, else the whole text is searched |
| nothing | all rows |

![The Data Tables dock with a filter](images/Data-Docks/filter.png)

- **Edits stay on their rows.** Editing, pasting, removing and undoing work on the rows of the file, not on the positions in the view. A paste fills the shown rows from the selected cell down and skips the hidden ones.
- **Rows don't vanish while you work.** A row you edit or add stays shown even when it no longer matches; the filter applies again when you change its text. A row brought back by undo is shown too.
- **Sorting and filtering combine:** the shown rows keep the sort order of the column title you clicked.
- **Keys:** Enter or Down returns to the table, Escape clears the filter (a second Escape returns to the table).
- **The filter clears when you switch** to another file or table of the dock, so the new table never opens with rows hidden.
- **No rows match:** when the filter hides every row, "No rows match" shows over the table.
- **A cell selection shrinks** to the cursor cell when the filter changes, so a copy, paste or delete never reaches cells that are no longer shown.
- The search matches the text a cell shows: enum names, `true`/`false`, numbers as written. The filter reads every row once: on a large CSV opened in blocks of 500 that takes a moment. A database table does not read its rows: SQLite runs one `LIKE` query, which ignores case for ASCII letters only (`a` matches `A`, `ä` does not match `Ä`); pending edits that are not saved yet are matched in memory.

## Undo, redo and save

The toolbar of every dock has the same buttons: insert and remove rows, undo, redo, save. In the table, Ctrl+Z undoes, Ctrl+Shift+Z redoes and Ctrl+S saves. A file with unsaved edits shows `(*)` in the side bar and the status line.

- JSON, YAML, TOML, INI and XML undo to the exact text of the file, comments and formatting included.
- CSV and catalogs undo edit by edit.
- Databases undo their pending edits, see [Databases](#databases).

The status line shows the file, the number of rows and columns, `(*)` and the number of issues. An edit that changes nothing (the same value pasted, a cell set to its own text) records no undo action; the status line says "Nothing changed: ...".

## The Script tab stays in sync

Open the same file as text (File > Open as Text in the dock, or the FileSystem context menu). Every table edit, undo and redo shows in the Script tab right away, before you save, and keeps the comments and formatting of the text. Text you type in the Script tab is taken over before the next table edit.

```gdscript
# Nothing to script: edit res://data/units.json in the Data Tables dock and the Script tab
# shows the new row at once. At runtime the same file is a JSON resource:
var units: JSON = load("res://data/units.json")
print(units.data.size())
```

```csharp
// At runtime the edited file is a JSON resource.
var units = GD.Load<Json>("res://data/units.json");
GD.Print(units.Data.AsGodotArray().Count);
```

```cpp
// GDExtension (godot-cpp): the edited file at runtime.
Ref<JSON> units = ResourceLoader::get_singleton()->load("res://data/units.json");
UtilityFunctions::print(Array(units->get_data()).size());
```

## Marked cells

| Color | Meaning | Tooltip |
|---|---|---|
| Error color (text and background) | the value does not fit the column type, or breaks the [data schema](Data-Schemas) of the file | the issue |
| Warning color (background) | a missing translation | "Missing translation" |
| Accent color (background) | a database edit that is not saved yet | "Not saved yet." |

A data schema whose file patterns match the file (project setting `filesystem/data/schema_files`) types the columns and checks the cells; you can also pick one in the toolbar for this session. The cells are checked again after each burst of edits.

## Translations

The Data Tables dock edits translation CSVs, CSVs opened as text files and localization catalogs as tables: one row per key, one column per locale, plus context, plural key and translator notes.

![The Data Tables dock with a catalog](images/Data-Docks/localization-catalog.png)

- **Plural forms** are one cell. Editing it opens a text box with one form per line; Ctrl+Enter applies.
- **Missing translations** are gaps, not errors: they are tinted and counted per locale in the status line ("Missing translations: de: 2").
- **Locales and notes:** **Add Locale...** in the toolbar, or right-click a column title for Add Locale, Add Note Column and Remove Locale.
- **Resource catalogs:** drop a resource from the FileSystem dock onto a cell to write its path.
- New keys are added at the end; a new row is read-only until its key is set. Undo of the key typed into a new row turns it back into a row without a key.
- A catalog is saved in place and reloaded when it changes outside the editor; a file deleted outside the editor closes in the dock.

## Databases

The Database dock lists the open databases with their tables and views in a side bar. Edits of rows stay pending, tinted in the accent color, until you save: Save writes the edits of all tables of the database in one transaction. If a row fails (a constraint, a type), nothing is written, the row is marked and the status line shows SQLite's message.

![The Database dock with a pending edit](images/Data-Docks/database-pending.png)

- The primary key and views are read-only. Set NULL in the Values menu clears a cell.
- Undo and redo work per database, also across its tables. The revert button drops the pending edits (and can be undone).
- Schema changes (Create with SQL, Edit Table, Add Column, Rename, Delete) are written at once and can't be undone.
- Rows are read in blocks of 500, so large tables open fast; sorting a column runs `ORDER BY` in the database.

## How each file becomes a table

| File | Columns and types | Rows | Edits go to |
|---|---|---|---|
| CSV | the header; types from the data schema of the file, else String | the rows; cells past the end of a short row are empty | the CSV |
| Large CSV (read only) | the header, String | read in blocks of 500 rows | - |
| JSON, YAML, TOML | the union of the keys, in first-seen order; a type when all values agree, else Variant | the dictionaries of an array at the root or under a top-level key | the file's data |
| INI sections | "Section" (rename a section by editing it), then the union of the keys | one row per section | the INI |
| INI list `[Name/0]`, `[Name/1]`, ... | the union of the keys | one row per item, renumbered when you add or remove one | the INI |
| XML | attributes, then text-only child elements, all String | the same-tag children of one element | the element tree |
| Localization catalog | key, context, plural (text) or type (resources), one column per locale, notes | one row per key; plural forms are one cell | the catalog, written on save |
| SQLite table or view | from the table, typed by affinity; the primary key and views are read only | read in blocks of 500 | pending until you save, then one transaction |

- **Absent cells:** a cell that a row does not have (a JSON key, an XML attribute, an SQL `NULL`) is absent and shown as a dash. It is never written as an empty value.
- **Column types:** a data schema that matches the file sets type, hint and required of its columns. The file's structure stays the same.
- **Renaming and retyping columns** changes the file in place: a renamed JSON key, INI key or XML attribute keeps its position.
- **Outside changes:** each table rebuilds when its file changes, for example when you type in the Script tab. Catalogs and databases are also checked against the file on disk.

## Platforms

The docks are part of the editor: Windows, Linux and macOS, and the Web editor (no threads are used; SQLite follows the SQLite module). Exported games do not contain them.

## Limitations

- Undo of a text file keeps a copy of the text per edit (as UTF-8): for files of many megabytes, prefer the Script tab.
- Changes of a database schema clear the undo history of that database.
