# Dataset Dock

The **Dataset** dock edits tabular data files as a table, next to the scene and the text editor. It is a bottom dock (resizable, maximizable, floating on a second monitor) for:

| File | Table | Rows | Columns |
|---|---|---|---|
| CSV / TSV (`CSV`) | the rows | one per line | the header (or 1, 2, 3, ...) |
| JSON, YAML (`JSON`, `YAML`) | an array of dictionaries, at the root or under a top-level key | one per dictionary | every key of any row, in first-seen order |
| TOML (`TOML`) | an array of tables (`[[unit]]`) | one per table | every key of any row |
| INI / CFG (`INI`) | the sections | one per section (the first column is the section name) | every key of any section |
| XML (`XML`) | the children of the root element with one tag | one per element | the attributes |

The rows do not need the same keys: the columns are the keys of all rows, and a row that has no value for a column shows a grey cell. Each row writes only its own keys; typing into a grey cell adds that key to that row only.

**Translation CSVs** open in the **Localization Table** dock (the former CSV Table dock), together with localization catalogs: a CSV imported as translation, or whose columns after the first are all locales (`en`, `de_DE`), notes (`_note`) or `?context` / `?plural`. A CSV with any other column (`unit,id,hp`) is data, even when a column looks like a locale (`id` is Indonesian). The **Open in Dataset Dock** item of the FileSystem context menu opens a translation CSV as a plain table too.

Here `units.csv` (name, hp, boss) is open: the file in the side bar on the left, the menus and the schema choice above the table, and the page buttons on the right.

![The Dataset dock with units.csv: side bar with the open file, menus File, Values and Table, schema choice, and a table with the rows knight and archer](images/Dataset-Dock/dataset-dock-csv.png)

Anything that is not table-shaped stays in the [Data File Inspector](Data-File-Inspector) tree and the text editor.

Editor only: games are not affected. Works in the Windows, Linux, macOS and Android editors and in the Web editor (no threads, no file access besides saving and exporting).

<!-- toc -->
**Contents**

1\. [Opening files](#opening-files)<br>
2\. [The dock](#the-dock)<br>
&emsp;2.1\. [File menu (also the right-click menu of the side bar)](#file-menu-also-the-right-click-menu-of-the-side-bar)<br>
&emsp;2.2\. [Values menu](#values-menu)<br>
&emsp;2.3\. [Table menu](#table-menu)<br>
&emsp;2.4\. [Keyboard](#keyboard)<br>
3\. [Typed values](#typed-values)<br>
4\. [How edits are stored](#how-edits-are-stored)<br>
5\. [The same edits from code](#the-same-edits-from-code)<br>
&emsp;5.1\. [GDScript](#gdscript)<br>
&emsp;5.2\. [C#](#c)<br>
&emsp;5.3\. [C++ (GDExtension)](#c-gdextension)<br>
6\. [See also](#see-also)<br>
7\. [Measurements](#measurements)
<!-- /toc -->

## Opening files

- **Double-click** in the FileSystem dock opens the text in the Script tab and the table in the Dataset dock; both show the same data. This happens for data CSVs, for arrays of at least two dictionaries that share at least one key, and for at least two XML elements of one tag. INI files open in the [INI Dock](INI-Dock); files above 4 MiB open as text only.
- **Automatically:** the docks open by themselves when you open a data file (see above): the Dataset dock for a table, the [INI Dock](INI-Dock) for INI files, the Localization Table for translation CSVs. The [Data File Inspector](Data-File-Inspector) only shows the summary and has no button for it.
- **FileSystem context menu** of a data file: **Open as Text** and **Open in Dataset Dock**. The context menu opens every table, also of INI files, translation CSVs, lists of unrelated objects and files above 4 MiB (the status line then says that each edit works on the whole file).

## The dock

- **Side bar:** the open files. Click one to switch; middle-click closes it; right-click shows the File menu. Each file has its **own undo history**: Ctrl+Z / Ctrl+Shift+Z in the table undo and redo only the edits of that file. An unsaved file shows `(*)`; closing it asks to save, discard or cancel.
- **Table:** 500 rows per page (Previous / Next), columns at least 120 px wide with horizontal scrolling. Bool values are check boxes. A column's tooltip shows its type ("Any type" while it has no value, "Mixed types" when the rows differ).
- **Table option:** a file with several tables (JSON keys with arrays of dictionaries, XML tags) shows a drop-down to pick one.
- **Empty tables:** deleting every row keeps the table open with its columns: Add Row and Undo still work.
- **Schema (CSV):** a `DataSchema` found by its file patterns types the cells (check boxes, enum drop-downs) and marks issues; pick another one to check against it.
- **Status line:** the last action, refused edits ("\"abc\" is not a valid int value."), schema issues.

### File menu (also the right-click menu of the side bar)

- **Save**: saves the file (Ctrl+S in the table)
- **Open as Text**: opens the file in the Script tab
- **Show in FileSystem**: selects the file in the FileSystem dock
- **Close / Close Others / Close All**: removes files from the side bar and drops their undo history; unsaved files ask first

### Values menu

- **Add Row**: appends a row; every column gets the default of its type (`""`, `0`, `false`); INI: a section `new_section`
- **Insert Row Above**: inserts it above the selected row
- **Delete Rows**: deletes the rows of the selected cells (also the Delete key)
- **Insert Column...**: asks for a name and inserts the column left of the selected cell's column (or at the end), in every row
- **Remove Column**: removes the column of the selected cell from every row
- **Undo / Redo**: the file's own history (Ctrl+Z, Ctrl+Shift+Z or Ctrl+Y in the table)

### Table menu

- **Export as CSV...**: writes the shown table as CSV (header first; INI: a `section` column)
- **Export as JSON...**: writes an array of objects (CSV cells as strings, other formats with their types; INI: section -> keys)

### Keyboard

Enter or double-click edits a cell, Ctrl+C / Ctrl+V copy and paste blocks as tab-separated text (from and to spreadsheets; rows pasted past the end become new rows), Delete deletes rows, Ctrl+Z / Ctrl+Shift+Z undo and redo, Ctrl+S saves. In INI tables, double-click the section name to rename it.

## Typed values

A cell keeps the type of its value:

| Type | Shown as | Typed text |
|---|---|---|
| String | the text | any text |
| int, float | the number (JSON whole numbers without `.0`) | a number, else the edit is refused |
| bool | a check box | `true`/`false`/`1`/`0` when pasted |
| null (JSON) | `null` | `null` |
| Array, Dictionary, Vector2, ... | JSON text in JSON files, Variant text (`Vector2(1, 2)`) elsewhere | text of the same type |

- An emptied cell of a number, bool or other non-text value removes the key from that row. An emptied `null` cell stays `null`.
- A new key takes the type of the column. In a column without a type (no value yet, or mixed types) the type is read from the text: `true`/`false` become a bool, `42` an int (JSON: a number), `1.5` a float, anything else a string. To store the word `true` as text there, edit the text in the text editor.
- XML attributes are always text.

## How edits are stored

- **CSV:** through the `CSV` API (`set_cells()`, `insert_row()`, `remove_row()`, `insert_column()`, `remove_column()`), one undo action per edit.
- **JSON, YAML, TOML, INI, XML:** the dock builds the next data, encodes it with the options of the file and commits `parse(new_text)` / `parse(old_text)`. Undo gives back the exact old text, with its comments and formatting.
- The first edit writes the whole file in the format's own style: comments of INI, YAML and TOML files and the JSON indentation can change (a notice says so once per file). Use the [INI Dock](INI-Dock) for commented INI files.
- JSON numbers are written with full precision, so untouched numbers keep their value. Integers above 2^53 (9007199254740992) are already rounded by `JSON.parse()`; keep such IDs as strings.
- A YAML file with several documents (`---`) is not edited as a table (the encoder writes only the first document).
- Undo keeps about one copy of the file text per edit. For files of several MiB, save and close the file now and then to free the history.

## The same edits from code

The dock uses the runtime API of the formats, so a tool script can do the same.

### GDScript

```gdscript
var csv := CSV.new()
csv.parse("name,hp\nknight,100\narcher,80\n")
csv.insert_column(1, "speed", "1.0")
csv.set_cells(0, 2, [PackedStringArray(["120"])])

var json := JSON.new()
json.parse(FileAccess.get_file_as_string("res://data/units.json"), true)
var rows: Array = json.data
rows[0]["hp"] = 120
var text := JSON.stringify(rows, "\t", false, true)
```

### C#

```csharp
var csv = new Csv();
csv.Parse("name,hp\nknight,100\narcher,80\n");
csv.InsertColumn(1, "speed", "1.0");
csv.SetCells(0, 2, new Godot.Collections.Array { new string[] { "120" } });

var json = new Json();
json.Parse(FileAccess.GetFileAsString("res://data/units.json"), true);
Godot.Collections.Array rows = json.Data.AsGodotArray();
rows[0].AsGodotDictionary()["hp"] = 120;
string text = Json.Stringify(rows, "\t", false, true);
```

### C++ (GDExtension)

```cpp
Ref<CSV> csv;
csv.instantiate();
csv->parse("name,hp\nknight,100\narcher,80\n");
csv->insert_column(1, "speed", "1.0");
Array cells;
cells.push_back(PackedStringArray({ "120" }));
csv->set_cells(0, 2, cells);

Ref<JSON> json;
json.instantiate();
json->parse(FileAccess::get_file_as_string("res://data/units.json"), true);
Array rows = json->get_data();
Dictionary first = rows[0];
first["hp"] = 120;
String text = JSON::stringify(rows, "\t", false, true);
```

## See also

[CSV](CSV), [INI Dock](INI-Dock), [Data File Inspector](Data-File-Inspector), [Localization Editor](Localization-Editor), issues #420, #436, #438.

## Measurements

None yet. Planned on the integration build: a 10,000-row CSV and a 10,000-record JSON, measured for open, cell edit, undo and the next frame.
