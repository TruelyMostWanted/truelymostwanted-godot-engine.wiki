# Data docks

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#437](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/437) [#436](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/436) [!518](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/518)

*Related: [Data Files: View Mode And Edit Mode](Data-Files-View-And-Edit-Mode), [SQLite Database Dock](SQLite-Database-Dock), [Serialize As And Deserialize From](Serialize-As-And-Deserialize-From), [Data Layout](Data-Layout), [Platforms](#platforms).*

You keep your units in `units.csv` and your levels in `levels.json`. Two docks show these files as tables and as trees, and edit them. A third dock opens SQLite databases. Version label of this build: `Truely 0.3.3 (Godot 4.8.0-stable-dotnet)`.

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [How it works](#how-it-works)<br>
3\. [Tables dock](#tables-dock)<br>
4\. [Tree dock](#tree-dock)<br>
5\. [Style: Truely theme](#style-truely-theme)<br>
6\. [Platforms](#platforms)<br>
7\. [Limits](#limits)<br>
8\. [Measurements](#measurements)
<!-- /toc -->

## Where you see it
- **Tables** dock: the lists of records of a file as a table.
- **Tree** dock: the whole file as a tree of nodes with attributes.
- **SQLite Database** dock: [its own page](SQLite-Database-Dock).
- Select a file in the FileSystem dock: the dock opens for files it can show. The Inspector shows a read-only preview of the same file.
- No dock buttons: the docks follow the file you select.

## How it works
- Every file has one document. The Script tab, the Tables dock and the Tree dock share its text, its unsaved state and its undo history ([View Mode And Edit Mode](Data-Files-View-And-Edit-Mode)).
- **View Mode** (default): the dock mirrors the text and cannot change it. A banner says so. **Edit Mode**: the dock edits the file and the Script tab is locked, with a note that names the dock.
- Formats: JSON, CSV, TSV, INI, XML, YAML and TOML. Anything a format of an editor plugin claims (`EditorDataFormat`) works too.
- Every format keeps the text outside the edited place. An edit that would rewrite comments asks first: **Comments Will Be Removed**, **Edit Anyway**.

## Tables dock
1. Select `units.csv`. The **Files** list names it, the **Tables** list shows its lists of records with the row count.
2. Pick a table. The grid shows the rows; the status line reads `file · table · 3 rows · read-only` in View Mode.
3. Press **Edit Mode**. The toolbar enables **+ Row**, **Duplicate**, **Delete**, **+ Column**, undo and redo.
4. Edit a cell. The text in the Script tab follows. An edit a cell refuses (a text in a number column, a repeated key) shows the reason and changes nothing.

- **Files** and **Tables** have a **Filter** field and show at least three rows each. Right-click a file: Show in FileSystem, Copy Name, Copy Path, Close.
- **Filter rows** shows the rows with a cell that contains the text.
- A file above the size limit is named in the Files list with its size, not shown ([Limit](Data-Files-View-And-Edit-Mode#file-size-limit)).
- An empty CSV asks for its first column (**Add First Column**). A file with no table says so.
- A nested value (a list in a cell) is edited in the Tree dock: the dock opens it there.
- Toolbar: **Layout**: a `DataLayout` gives each column a type, so a cell gets the right editor and a value that does not fit is red. Menu: No Layout, Load Layout, Create DataLayout from This Table (saved as a `.tres`). A binary table (`.gdtable`) needs the `BinaryLayout` it was written with.
- Columns: right-click a title for rename, change type, move, remove. A click on a title sorts the view; **Apply Sort Order** writes the order into the file.
- Rows: move up or down, copy; a copy asks for a new key when the table has a key column.

## Tree dock
1. Select `levels.json`. **Files** lists it, the tree shows its nodes (`List`, `Object`, ...), the right side the attributes of the selected node.
2. Pick a node. Edit Mode enables **Add Node**, **Add Attribute**, **Rename**, **Duplicate**, **Delete**, **Move Up**, **Move Down**, **Edit Value** and **Change Type**.
3. **Copy Path** gives the path of the node in the notation of the file; **Copy Value** its value.
4. **Filter attributes** (second row of the toolbar) shows the attributes whose name or value contains the text; Enter goes to the next node that has it.
5. **Layout** types the attributes of the selected node, as in the Tables dock.

- CSV and Markdown are no tree files; the dock says which files it takes (JSON, INI, XML, YAML, TOML).
- A YAML or TOML edit that rewrites comments says so after it and offers to repeat it.
- A text that cannot be read as a tree says that and points to the script editor.

## Style: Truely theme
- Editor Settings, `interface/theme/style`: **Modern** (default), **Classic**, **Truely**. Truely is Modern with a fixed dark, flat palette.
- All data docks and dialogs use shared theme variations (`FileData*`), so each style restyles them. Dim, head, type and hint text keep a contrast of at least 4.5 on the selected row.

## Platforms
Editor only; no code of the docks runs in a game. Games use the same files through the serializers ([Text Serialization](Text-Serialization)).

## Limits
- A file above the size limit (4 MiB by default) is not shown in the docks. There is no streaming of data files in 0.3.3.
- Localization catalogs ([Localization Editor](Localization-Editor)), Statistics and Achievements resources open in the Tables dock, not in the Tree dock.
- No schema: types come from a `DataLayout`; `DataTable.validate()` checks the key column only.

## Measurements
Windows 11, AMD Ryzen 9 9900X, editor build (`target=editor`, mono, no `dev_build`), headless, one cell edit through the dock model. Expected: below the baseline before the fix (the text was parsed once per row).

| File, size | Expected (baseline before the fix) | Measured |
|---|---|---|
| INI 50 KiB | below 4127 ms | 41 ms |
| CSV 50 KiB | below 5274 ms | 28 ms |
| INI 1 MiB | baseline: more than 45 s from 100 KiB up | 1462 ms |
| CSV 1 MiB | baseline: more than 45 s from 100 KiB up | 952 ms |
| XML 50 KiB / 1 MiB | baseline first | 47 ms / 939 ms |
| TOML 50 KiB / 1 MiB | baseline first | 12 ms / 363 ms |
| YAML 50 KiB / 1 MiB | baseline first | 13 ms / 481 ms |

Every edit still parses the whole text several times: a 1 MiB table takes 0.4 to 1.5 seconds per edit.
