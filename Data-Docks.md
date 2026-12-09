# Data docks

Edit the data files of a project in the editor. There are two data docks, and they work the same way:

- **Data Tree**: the structure of a file. JSON, YAML, TOML, INI, XML and path CSV files as a tree of containers; the selected container is a table.
- **Data Tables**: every table. CSV, JSON, YAML, TOML, INI and XML files, translation CSVs, localization catalogs and SQLite databases, each file with its tables in a side bar.

Both docks show a container in the same virtualized table control, so a file with 100,000 rows scrolls as fast as one with ten. They have the same toolbar, search, status line and keys. A container you see in one dock opens in the other with one click.

<!-- toc -->
**Contents**

1\. [How it works](#how-it-works)<br>
2\. [Open a file](#open-a-file)<br>
3\. [Data Tables](#data-tables)<br>
4\. [Data Tree](#data-tree)<br>
5\. [Edit cells, rows and columns](#edit-cells-rows-and-columns)<br>
6\. [Edits keep the text of the file](#edits-keep-the-text-of-the-file)<br>
7\. [Search and filter](#search-and-filter)<br>
8\. [Undo, redo and save](#undo-redo-and-save)<br>
9\. [The Script tab stays in sync](#the-script-tab-stays-in-sync)<br>
10\. [Schema](#schema)<br>
11\. [Marked cells](#marked-cells)<br>
12\. [Translations](#translations)<br>
13\. [Databases](#databases)<br>
14\. [How each file becomes a table](#how-each-file-becomes-a-table)<br>
15\. [Platforms](#platforms)<br>
16\. [Limits](#limits)
<!-- /toc -->

## How it works

- A file is read once into a plain [DataTable](Class-DataTable). The dock edits that table and writes it back into the file's own data. Nothing else of the file changes.
- An edit lands in the file's resource right away; **Save** writes it to disk.
- Each file (each database) has its own undo history. Undo in a dock never undoes an edit of another file or of the scene.
- The docks are editor features, there is no scripting API to learn. The same formats and the [DataTable](Class-DataTable) model are available to games and tools at runtime.

![The Data Tables dock with a JSON file](images/Data-Docks/data-table.png)

## Open a file

- There are no dock buttons. A dock shows up when you open a file for it, and keeps its files while you edit other things.
- Double-click a file in the FileSystem dock, or use its context menu: **Open as Table**, **Open as Tree**, **Open as Text**.

| File | Opens in | On double-click |
|---|---|---|
| CSV with data, translation CSV, localization catalog | Data Tables | yes |
| `Statistics` or `Achievements` resource (`.tres`) | Data Tables | yes |
| JSON, YAML, TOML with an array of records that share a key | Data Tables | yes |
| XML with at least two elements of one tag | Data Tables | yes |
| Any other JSON, YAML, TOML, INI or XML file | Data Tree | yes |
| INI | Data Tree; Data Tables from the context menu | - |
| CSV with the header `Path,Key,Value` | Data Tree | yes |
| SQLite database (`.db`, `.sqlite`, `.sqlite3`, `.db3`) | Data Tables | yes |

Files larger than 4 MiB open as text on double-click; the context menu opens them anyway.

## Data Tables

- **Side bar:** the open files, each with its tables (`items (3)`). A file with one table of its own (a CSV, a catalog) shows no child. Click a table to show it. The **x** closes a file; right-click shows the file menu.
- **Toolbar:** menus **File** (Save, Open as Text, Show in FileSystem, Close, Close Others, Close All) and **Table** (New Table, Save Table As in every table format), flat icon buttons for add row, remove rows, undo, redo and save, the search field and the schema field. Hover a button for its key.
- **Status line:** rows shown and selected, the file with `(*)` when unsaved, the number of columns, and the issues. Catalogs show keys, locales and missing translations per locale.
- **Empty state:** with no file open, the table says what to open.
- The width of the side bar is saved with the editor layout.

## Data Tree

![The Data Tree dock with an XML file](images/Data-Docks/data-tree.png)

- **Left:** the open files. **Middle:** the tree. **Right:** the selected container as a table, with the toolbar of the Data Tables dock.
- Only containers are tree nodes, labeled `Name (n rows)` with the rows of their table. There are no index children. A mixed XML parent counts only its text elements, because only they are rows of its table.
- An **Array** is one row per element. A **Dictionary** is one row per entry: the column `Key` holds the key, the other columns are the keys of the entries. Plain values are the column `value`.
- A nested container is a read-only cell, `{3 keys}` or `[4 items]`. **Double-click** it to select that container in the tree.
- **Open as Table** (right-click menu of the tree) shows the selected container in the Data Tables dock, also when the file has no table-shaped data.
- Right-click a node: Add Container, Add List, Rename, Remove. Double-click a node name renames it.
- The two splits are saved with the editor layout.

![A container with nested containers as summary cells](images/Data-Docks/data-tree-nested.png)

```gdscript
# Nothing to script: edit res://data/game.json in the Data Tree dock.
# At runtime the same file is a JSON resource:
var data: Dictionary = load("res://data/game.json").data
print(data["items"][0]["name"])
```

```csharp
// The same file at runtime.
var json = GD.Load<Json>("res://data/game.json");
var data = json.Data.AsGodotDictionary();
GD.Print(data["items"]);
```

```cpp
// GDExtension: the same file at runtime.
Ref<JSON> json = ResourceLoader::get_singleton()->load("res://data/game.json");
Dictionary data = json->get_data();
```

## Edit cells, rows and columns

| Action | Keys and mouse |
|---|---|
| Edit a cell | double-click, Enter or F2; the editor fits the column type (number, check box, color, enum) |
| Insert a row | Insert, or the **+** button (below the selected cell; catalogs and databases add at the end) |
| Remove rows | Delete, or the trash button |
| Copy, paste | Ctrl+C, Ctrl+V (cells as tab-separated text, also to and from spreadsheets) |
| Sort | click a column title (only the view is sorted, not the file) |
| Column actions | right-click a column title: insert, rename, change type, remove |

- Every edit is one undo action: a cell, a paste of many cells, a row, a column.
- A list of texts in a cell (a `PackedStringArray`) shows as one line with a middle dot, `an apple · apples`, and edits with one text per line; Ctrl+Enter applies.

## Edits keep the text of the file

A JSON file changed in the Data Tree or Data Tables dock keeps its text. Only the entry you edited changes; key order, spacing, number spelling (`1.50`, `1e3`), indentation and line endings of everything else stay as you wrote them.

- **Kept:** set value, rename key, add, remove and move patch the kept text. A new entry copies the white space and colon style of the last entry of its container (tabs, spaces, compact files, CRLF).
- **No change, no write:** a value you commit unchanged writes nothing and does not mark the file as changed.
- **One edit:** many edits at once (paste, set container) are one check, one change and one undo step.
- **Verify:** after each patch the editor reads the result back. Up to 256 KiB it checks the whole file, above that the changed part. Files up to 4 MiB are kept this way.
- **Fallback:** if the result does not read back as the edited data, or the file is larger than 4 MiB, the file's text is dropped, the data edit stays, and the next save writes the data in canonical form. The dock shows one notice for this.
- **Save:** saving never reformats a data file by itself. The text stays unless an edit fell back.
- **INI:** set value, rename, add, remove and move keep the text too. A moved key or section takes the comment lines directly above it along; a section moves with its sub-sections (`[A]`, `[A/B]`). A blank line between a comment and its entry detaches the comment, so it stays. A moved list item is renumbered. If a move cannot be checked, the file is written again and the dock shows the notice in its status line until the next save.

This is editor behaviour with no script API: GDScript and C# need no code for it.

## Search and filter

- **Ctrl+F** in the table jumps to the **Search** field. The table shows only the rows with a cell that contains the text, ignoring case. The status line counts `2 / 40 rows`.

| Type | Shows |
|---|---|
| `knight` | rows with "knight" (or "Knight") in any column |
| `hp: 5` | rows whose `hp` column contains "5"; the part before the colon must be a column name, else the whole text is searched |
| nothing | all rows |

- **Edits stay on their rows.** Editing, pasting, removing and undoing work on the rows of the file, not on the positions in the view.
- **Rows don't vanish while you work.** A row you edit or add stays shown even when it no longer matches.
- **Keys:** Enter or Down returns to the table, Escape clears the filter.
- **The filter clears when you switch** to another file or table.
- The search matches the text a cell shows: enum names, `true`/`false`, numbers as written. A database table runs one `LIKE` query (ignores case for ASCII letters only); pending edits are matched in memory.

![The Data Tables dock with a filter](images/Data-Docks/filter.png)

## Undo, redo and save

- Ctrl+Z undoes, Ctrl+Shift+Z redoes, Ctrl+S saves (in the table). The toolbar buttons do the same.
- A file with unsaved edits shows `(*)` in the side bar and the status line.
- JSON, YAML, TOML, INI and XML undo to the exact text of the file, comments and formatting included. CSV and catalogs undo edit by edit. Databases undo their pending edits.
- An edit that changes nothing records no undo action; the status line says "Nothing changed".

## The Script tab stays in sync

- Open the same file as text (File > Open as Text). Every table edit, undo and redo shows in the Script tab right away, before you save. Text you type there is taken over before the next table edit.
- **YAML and TOML keep their comments** outside the edited key: only the lines of the key you edit are replaced (see [Limits](#limits)).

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

## Schema

- The schema field is in the toolbar of both docks. A [data schema](Data-Schemas) types the cells and checks them.
- **Click the field** to open the schema in the Inspector.
- A schema is found for a file by its `file_patterns`, listed in the project setting `filesystem/data_tables/schema_files`.
- **New DataTableSchema** (field menu) builds a schema from the columns of the shown table (names and types), sets `file_patterns` to this file, asks where to save it, lists it in `filesystem/data_tables/schema_files` and uses it for the file. It opens in the Inspector: change types or add hints there. The next time the file opens, its cells are typed.
- The other dock picks up a schema made in one dock when you show the file again.

## Marked cells

| Color | Meaning | Tooltip |
|---|---|---|
| Error color (text and background) | the value does not fit the column type, or breaks the data schema | the issue |
| Warning color (background) | a missing translation | "Missing translation" |
| Accent color (background) | a database edit that is not saved yet | "Not saved yet." |

## Translations

The Data Tables dock edits translation CSVs and localization catalogs: one row per key, one column per locale, plus context, plural and translator notes.

![The Data Tables dock with a text catalog: one row per key, one column per locale](images/Data-Docks/data-table-catalog.png)

- **Plural forms** are rows: the key repeats, and the plural column holds the form number (`1`, `2`).
- **Missing translations** are gaps, not errors: tinted and counted per locale in the status line.
- **Locales and notes:** **Add Locale...** in the toolbar, or right-click a column title for Add Locale, Add Note Column and Remove Locale.
- **Resource catalogs:** drop a resource from the FileSystem dock onto a cell to write its path.
- A catalog is saved in place and reloaded when it changes outside the editor.

## Databases

SQLite databases open in the Data Tables dock with their tables and views in the side bar. Two more tabs show up, **SQL** and **Keys**, and a **Database** menu.

![The Data Tables dock with a pending database edit](images/Data-Docks/database-pending.png)

- Edits of rows stay pending, tinted in the accent color, until you save. Save writes the edits of all tables of the database in one transaction. If a row fails, nothing is written, the row is marked and the status line shows SQLite's message.
- **SQL** runs a query (read only) or SQL in one transaction. **Keys** lists primary and foreign keys.
- The primary key and views are read-only. Set Cell to NULL, Edit Table, Add Column, Rename and Delete are in the Database menu.
- Schema changes are written at once and clear the undo history of the database.
- Modules add such tabs and menus to the dock through `DataTableEditor::register_extension()`; the SQLite module is the first.

## How each file becomes a table

| File | Columns and types | Rows | Edits go to |
|---|---|---|---|
| CSV | the header; types from the data schema, else String | the rows | the CSV |
| JSON, YAML, TOML | the union of the keys, in first-seen order; a type when all values agree, else Variant | the elements of an array, or the entries of a dictionary with the column `Key` | the container in the file |
| INI | "Section", then the union of the keys; lists `[Name/0]` are tables too | one row per section or item | the INI |
| XML | attributes, then text-only child elements, all String | the same-tag children of one element | the element tree |
| Localization catalog | key, context, plural, one column per locale, notes | one row per key and plural form | the catalog, on save |
| SQLite table or view | from the table, typed by affinity | read in blocks of 500 | pending until you save |

- **Absent cells:** a cell that a row does not have (a JSON key, an XML attribute, an SQL `NULL`) is shown as a dash and never written as an empty value.
- **Renaming and retyping columns** changes the file in place; a renamed key keeps its position.
- **Outside changes:** each table rebuilds when its file changes, for example when you type in the Script tab.

## Platforms

The docks are part of the editor: Windows, Linux and macOS, and the Web editor (no threads; the SQLite tabs only exist where the SQLite module does). Exported games do not contain them.

## Limits

- **Comments inside the edited top-level key are lost** in YAML and TOML. A table edit writes again only the top-level key that holds the edited container (`config` for a table at `config/units`); every comment and blank line outside that key stays. A comment inside it is lost, because the encoder does not write comments.
- A YAML file whose root is an array, or a result that would not read back as the edited data, is written again as a whole: its comments go.
- **XML mixed parents are not a table.** In `<units><unit/><unit/><note/></units>` the table of `units` holds only the text elements (here `note`); the repeated `unit` elements are not rows of it. Only an element whose children all share one tag is a list. The label in the tree counts those rows.
- **JSON numbers:** a column of whole numbers is an int column, so an edit writes `100`, not `100.0`. One decimal in a column keeps it a float.
- Undo of a text file keeps a copy of the text per edit (as UTF-8): for files of many megabytes, prefer the Script tab.
- The Inspector of a `DataTableSchema` shows a `&` in front of the empty `key_column`. That mark is the Inspector's sign for a StringName property.
