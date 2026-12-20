# Data Formats Playtest

<!-- no version box -->

Playtest of the data formats and their editor docks (tracker #881).

- Date: 2026-12-11. Build `truely-godot-engine` at aabaee26f9 (runs A, B and D used the build just before it, without the SQLite fix pass).
- Windows 11, editor with Mono, editor build (`target=editor`, not a dev build), windowed. Machine: developer PC (Windows 11); CPU load from parallel editors varied.
- Scripted clicks: controls were pressed or emitted from an editor scenario. No OS mouse or keyboard automation.
- Four runs: A (JSON, CSV, INI), B (XML, YAML, TOML), C (Binary Layout, SQLite), D (cross-format, docks, UI/UX).
- Totals: 0 crashes, 0 hangs. Run A: 251 PASS / 6 FAIL of 266 checks. Run B: 156 PASS / 4 FAIL. Run C: 145 PASS / 9 FAIL. Run D: 256 PASS / 16 FAIL.
- Test type: typed `Array[Item]` (name, count, price, enum, Color, nested object, PackedStringArray), see the class pages.

<!-- toc -->
**Contents**

1\. [Summary](#summary)<br>
2\. [How to read the steps](#how-to-read-the-steps)<br>
3\. [JSON](#json)<br>
&emsp;3.1\. [Dock steps](#dock-steps)<br>
&emsp;3.2\. [Script steps](#script-steps)<br>
4\. [CSV](#csv)<br>
&emsp;4.1\. [Dock steps](#dock-steps-1)<br>
&emsp;4.2\. [Script steps](#script-steps-1)<br>
5\. [INI](#ini)<br>
&emsp;5.1\. [Dock steps](#dock-steps-2)<br>
&emsp;5.2\. [Script steps](#script-steps-2)<br>
6\. [XML](#xml)<br>
&emsp;6.1\. [Dock steps](#dock-steps-3)<br>
&emsp;6.2\. [Script steps](#script-steps-3)<br>
7\. [TOML](#toml)<br>
&emsp;7.1\. [Dock steps](#dock-steps-4)<br>
&emsp;7.2\. [Script steps](#script-steps-4)<br>
8\. [YAML](#yaml)<br>
&emsp;8.1\. [Dock steps](#dock-steps-5)<br>
&emsp;8.2\. [Script steps](#script-steps-5)<br>
9\. [Binary Layout](#binary-layout)<br>
&emsp;9.1\. [Dock steps (Inspector)](#dock-steps-inspector)<br>
&emsp;9.2\. [Script steps](#script-steps-6)<br>
10\. [SQLite](#sqlite)<br>
&emsp;10.1\. [Dock steps](#dock-steps-6)<br>
&emsp;10.2\. [Script steps](#script-steps-7)<br>
11\. [Export Data As / Import Data From and Save Table As](#export-data-as--import-data-from-and-save-table-as)<br>
&emsp;11.1\. [Dock steps](#dock-steps-7)<br>
12\. [Not built yet](#not-built-yet)<br>
13\. [Bugs found](#bugs-found)<br>
14\. [UI/UX notes](#uiux-notes)<br>
15\. [Open questions](#open-questions)<br>
16\. [Measurements](#measurements)
<!-- /toc -->

## Summary

| Format | Result | Verdict |
|---|---|---|
| JSON | PASS | Script tab, Data Tree/Tables dock, API and options all work |
| CSV | FAIL | Works, but `header = false` does not round trip and an empty `PackedStringArray` comes back as `null` |
| INI | PASS | Works; a single object cannot be read back (`deserialize(text, Item)`) |
| XML | PASS | Script tab, dock, API and options work |
| YAML | FAIL | API works; no editor support (no dock, no menu entry, no parse errors) since #853 |
| TOML | PASS | Script tab, dock, API and options work |
| Binary Layout | FAIL | API works, but `create_from_class` loses fields of an inner object list (data loss) |
| SQLite | PASS | Dock, SQL tab and API work (100,000 rows open with paging); some minor UX bugs |
| Export Data As / Import Data From | FAIL | JSON, INI, XML, TOML work; CSV and YAML write nothing and say nothing |

Terms: PASS = works as expected, FAIL = wrong result or missing feature, CRASH and HANG = none found.

## How to read the steps

- **Dock steps**: what you do in the editor. **Script steps**: what a script does with a typed `Array[Item]` (see the class pages).
- Each step ends with PASS or FAIL.

## JSON

### Dock steps

1. **Create `new.json` (Script > File > New Text File, or FileSystem > Create New > TextFile) and type valid text** -> the file opens in the Script tab, text is kept **PASS**

![JSON step 1](images/Data-Formats-Playtest/pt-a-json-1d-new-file-in-script-tab.png)

2. **Save (Ctrl+S), close, reopen** -> text is equal **PASS**
3. **Type broken text and save** -> the Script tab marks the error line, red status line; no crash **PASS**
4. **Select the file in the FileSystem dock** -> the **Data Tree / Data Tables** dock opens by itself, rows are shown **PASS**

![JSON step 4](images/Data-Formats-Playtest/pt-a-json-2a-dock-opened.png)

5. **Edit a cell** -> the file shows `(*)` **PASS**

![JSON step 5](images/Data-Formats-Playtest/pt-a-json-2c-cell-edited.png)

6. **Ctrl+S in the grid** -> the file is saved and the Script tab text follows the edit **PASS**

![JSON step 6](images/Data-Formats-Playtest/pt-a-json-2d-script-tab-follows.png)

7. **Ctrl+Z / Ctrl+Y** -> the edit is undone / redone **PASS**
8. **Open a broken file in the dock** -> status line `The text can't be parsed: ...` **PASS**

![JSON step 8](images/Data-Formats-Playtest/pt-a-json-2h-broken-file-dock.png)


### Script steps

1. `JSONSerializer.serialize(items)` / `try_serialize` -> text **PASS**
2. `serialize_to_file`, `try_serialize_to_file`, `request_serialize_to_file` -> file written **PASS**
3. `JSONDeserializer.deserialize_into(text, items)` and `deserialize_from_file_into`, `try_` and `request_` forms -> round trip equal (name, count, price, enum, Color, nested object, PackedStringArray) **PASS**
4. Options (see the `JSONOptions` class page) -> values round trip **PASS**
   - Indent: tab, 2 spaces, empty = one line; a bad indent is refused with an error and falls back to the tab.
5. Errors: missing file (ERR 7), broken text (ERR 43 with line and column), bad target folder, null target -> `DataResult` with message, no crash **PASS**

Edge cases (empty file, BOM, scalar JSON, `1e300`, unicode, deep nesting, 554-row file): no crash, 554 rows open in 0.4 to 0.5 s.


## CSV

### Dock steps

1. **Create `new.csv` (Script > File > New Text File, or FileSystem > Create New > TextFile) and type valid text** -> the file opens in the Script tab, text is kept **PASS**

![CSV step 1](images/Data-Formats-Playtest/pt-a-csv-1e-valid-text-typed.png)

2. **Save (Ctrl+S), close, reopen** -> text is equal **PASS**
3. **Type broken text and save** -> the Script tab marks the error line, red status line; no crash **PASS**
4. **Select the file in the FileSystem dock** -> the **Data Tables** dock opens by itself, rows are shown **PASS**

![CSV step 4](images/Data-Formats-Playtest/pt-a-csv-2a-dock-opened.png)

5. **Edit a cell** -> the file shows `(*)` **PASS**

![CSV step 5](images/Data-Formats-Playtest/pt-a-csv-2c-cell-edited.png)

6. **Ctrl+S in the grid** -> the file is saved and the Script tab text follows the edit **PASS**

![CSV step 6](images/Data-Formats-Playtest/pt-a-csv-2d-script-tab-follows.png)

7. **Ctrl+Z / Ctrl+Y** -> the edit is undone / redone **PASS**
8. **Open a broken file in the dock** -> status line `The text can't be parsed: ...` **FAIL (CSV only: dock says No rows / No issues, bug 6)**

![CSV step 8](images/Data-Formats-Playtest/pt-a-csv-2h-broken-file-dock.png)


### Script steps

1. `CSVSerializer.serialize(items)` / `try_serialize` -> text **PASS**
2. `serialize_to_file`, `try_serialize_to_file`, `request_serialize_to_file` -> file written **PASS**
3. `CSVDeserializer.deserialize_into(text, items)` and `deserialize_from_file_into`, `try_` and `request_` forms -> round trip equal (name, count, price, enum, Color, nested object, PackedStringArray) **PASS**
4. Options (see the `CSVOptions` class page) -> values round trip **PASS**
   - `separator` `;` and tab, CRLF line ending, `key`: PASS. **`header = false`: FAIL** (8 cells per line, 7 columns on read: `Invalid data`).
   - An empty `PackedStringArray` comes back as `null`: **FAIL** (run D).
5. Errors: missing file (ERR 7), broken text (ERR 43 with line and column), bad target folder, null target -> `DataResult` with message, no crash **PASS**


## INI

### Dock steps

1. **Create `new.ini` (Script > File > New Text File, or FileSystem > Create New > TextFile) and type valid text** -> the file opens in the Script tab, text is kept **PASS**

![INI step 1](images/Data-Formats-Playtest/pt-a-ini-1e-valid-text-typed.png)

2. **Save (Ctrl+S), close, reopen** -> text is equal **PASS**
3. **Type broken text and save** -> the Script tab marks the error line, red status line; no crash **PASS**
4. **Select the file in the FileSystem dock** -> the **Data Tree** dock opens by itself, rows are shown **PASS**

![INI step 4](images/Data-Formats-Playtest/pt-a-ini-2a-dock-opened.png)

5. **Edit a cell** -> the file shows `(*)` **PASS**

![INI step 5](images/Data-Formats-Playtest/pt-a-ini-2c-cell-edited.png)

6. **Ctrl+S in the grid** -> the file is saved and the Script tab text follows the edit **PASS**

![INI step 6](images/Data-Formats-Playtest/pt-a-ini-2d-script-tab-follows.png)

7. **Ctrl+Z / Ctrl+Y** -> the edit is undone / redone **PASS**
8. **Open a broken file in the dock** -> status line `The text can't be parsed: ...` **PASS**

![INI step 8](images/Data-Formats-Playtest/pt-a-ini-2h-broken-file-dock.png)


### Script steps

1. `INISerializer.serialize(items)` / `try_serialize` -> text **PASS**
2. `serialize_to_file`, `try_serialize_to_file`, `request_serialize_to_file` -> file written **PASS**
3. `INIDeserializer.deserialize_into(text, items)` and `deserialize_from_file_into`, `try_` and `request_` forms -> round trip equal (name, count, price, enum, Color, nested object, PackedStringArray) **PASS**
4. Options (see the `INIOptions` class page) -> values round trip **PASS**
   - `blank_line`, `name`: PASS. INI comments (`; Sample file`) survive a dock edit.
   - `INIDeserializer.deserialize(INISerializer.serialize(item), Item)` for a single object: **FAIL** (`An object needs a dictionary of values`).
5. Errors: missing file (ERR 7), broken text (ERR 43 with line and column), bad target folder, null target -> `DataResult` with message, no crash **PASS**


## XML

### Dock steps

1. **Create `new.xml` (Script > File > New Text File, or FileSystem > Create New > TextFile) and type valid text** -> the file opens in the Script tab, text is kept **PASS**

![XML step 1](images/Data-Formats-Playtest/pt-B-xml-1d-typed-valid.png)

2. **Save (Ctrl+S), close, reopen** -> text is equal **PASS**
3. **Type broken text and save** -> the Script tab marks the error line, red status line; no crash **PASS**
4. **Select the file in the FileSystem dock** -> the **Data Tree** dock opens by itself, rows are shown **PASS**

![XML step 4](images/Data-Formats-Playtest/pt-B-xml-2a-dock-open.png)

5. **Edit a cell** -> the file shows `(*)` **PASS**

![XML step 5](images/Data-Formats-Playtest/pt-B-xml-2d-dock-edited.png)

6. **Ctrl+S in the grid** -> the file is saved and the Script tab text follows the edit **PASS**

![XML step 6](images/Data-Formats-Playtest/pt-B-xml-2e-dock-saved.png)

7. **Ctrl+Z / Ctrl+Y** -> the edit is undone / redone **PASS**
8. **Open a broken file in the dock** -> status line `The text can't be parsed: ...` **PASS**

![XML step 8](images/Data-Formats-Playtest/pt-B-xml-1g-broken-error.png)


### Script steps

1. `XMLSerializer.serialize(items)` / `try_serialize` -> text **PASS**
2. `serialize_to_file`, `try_serialize_to_file`, `request_serialize_to_file` -> file written **PASS**
3. `XMLDeserializer.deserialize_into(text, items)` and `deserialize_from_file_into`, `try_` and `request_` forms -> round trip equal (name, count, price, enum, Color, nested object, PackedStringArray) **PASS**
4. Options (see the `XMLOptions` class page) -> values round trip **PASS**
   - `indent`, `name`, `record_name`: PASS. Text with quotes and `<>&` round trips.
5. Errors: missing file (ERR 7), broken text (ERR 43 with line and column), bad target folder, null target -> `DataResult` with message, no crash **PASS**

XML comments (`<!-- -->`) survive View -> Edit -> Save.


## TOML

### Dock steps

1. **Create `new.toml` (Script > File > New Text File, or FileSystem > Create New > TextFile) and type valid text** -> the file opens in the Script tab, text is kept **PASS**

![TOML step 1](images/Data-Formats-Playtest/pt-B-toml-1d-typed-valid.png)

2. **Save (Ctrl+S), close, reopen** -> text is equal **PASS**
3. **Type broken text and save** -> the Script tab marks the error line, red status line; no crash **PASS**
4. **Select the file in the FileSystem dock** -> the **Data Tree** dock opens by itself, rows are shown **PASS**

![TOML step 4](images/Data-Formats-Playtest/pt-B-toml-2a-dock-open.png)

5. **Edit a cell** -> the file shows `(*)` **PASS**

![TOML step 5](images/Data-Formats-Playtest/pt-B-toml-2d-dock-edited.png)

6. **Ctrl+S in the grid** -> the file is saved and the Script tab text follows the edit **PASS**

![TOML step 6](images/Data-Formats-Playtest/pt-B-toml-2e-dock-saved.png)

7. **Ctrl+Z / Ctrl+Y** -> the edit is undone / redone **PASS**
8. **Open a broken file in the dock** -> status line `The text can't be parsed: ...` **PASS**

![TOML step 8](images/Data-Formats-Playtest/pt-B-toml-1g-broken-error.png)


### Script steps

1. `TOMLSerializer.serialize(items)` / `try_serialize` -> text **PASS**
2. `serialize_to_file`, `try_serialize_to_file`, `request_serialize_to_file` -> file written **PASS**
3. `TOMLDeserializer.deserialize_into(text, items)` and `deserialize_from_file_into`, `try_` and `request_` forms -> round trip equal (name, count, price, enum, Color, nested object, PackedStringArray) **PASS**
4. Options (see the `TOMLOptions` class page) -> values round trip **PASS**
   - `blank_line`, quotes: PASS.
5. Errors: missing file (ERR 7), broken text (ERR 43 with line and column), bad target folder, null target -> `DataResult` with message, no crash **PASS**

TOML comments (`#`) survive View -> Edit -> Save.


## YAML

### Dock steps

1. Create `new.yaml` (FileSystem > Create New > TextFile), type valid text, save, close, reopen -> opens as plain text with the YAML highlighter, text is equal **PASS**
2. Type broken YAML -> no error is shown **FAIL** (plain CodeEdit, consequence of #853)
3. Right-click the file in the FileSystem dock -> no `Open as Tree` / `Open as Table` **FAIL** (not built, see below)

![YAML context menu](images/Data-Formats-Playtest/pt-B-yaml-2a-context-menu.png)

4. Inspector > Resource menu > Export Data As > YAML -> disabled with "YAML is not in this build." **FAIL** (not built)

![Export formats popup](images/Data-Formats-Playtest/pt-B-menu-3C3-export-formats-popup.png)

### Script steps

1. `YAMLSerializer.serialize(items)` / `try_serialize` -> text **PASS**
2. `serialize_to_file`, `try_serialize_to_file`, `request_serialize_to_file` -> file written **PASS**
3. `YAMLDeserializer.deserialize_into(text, items)` and `deserialize_from_file_into`, `try_` and `request_` forms -> round trip equal (name, count, price, enum, Color, nested object, PackedStringArray) **PASS**
4. Options (see the `YAMLOptions` class page) -> values round trip **PASS**
   - `indent_width` 2 to 8: PASS. Errors have no `YAMLDeserializer:` prefix and say `(line 0)` for non-parse errors (bug 12).
5. Errors: missing file (ERR 7), broken text (ERR 43 with line and column), bad target folder, null target -> `DataResult` with message, no crash **PASS**

## Binary Layout

There is no dock and no Script tab support: a `.bin` file is not a resource. A `BinaryLayout` `.tres` opens in the Inspector only.

### Dock steps (Inspector)

1. Open a `BinaryLayout` `.tres` -> Inspector shows `Truncate`, `Inner Layouts`, foldable `Fields` **PASS**

![BinaryLayout in the Inspector](images/Data-Formats-Playtest/pt-c-binary-2a-layout-in-inspector.png)

2. Open a layout with inner layouts -> the value cell is cut (`Dictionary[String`) **PASS** (UI note)

![Nested layout](images/Data-Formats-Playtest/pt-c-binary-2c-nested-layout-in-inspector.png)

3. Double click a `.bin` file -> `No loader found for resource` **PASS** (expected, no loader)

### Script steps

1. `BinaryLayout.create_from_class(Array[Item])` for a flat class -> layout with all fields **PASS**
2. Same for a class with an inner list `effects: Array[PtEffect]` -> inner layout has only `parent`; `label` and `power` are missing, round trip gives empty label and power 0 **FAIL** (bug 1, data loss)
3. `serialize`, `serialize_to_file`, `deserialize_into`, `try_`, `request_`, `build_on_worker`, Writer and Reader -> round trip equal **PASS**
4. Hand-added fields in the inner layout -> round trip equal **PASS** (workaround)
5. Errors: truncated file (ERR_FILE_CORRUPT), text too long, int8 overflow, duplicate field, null layout, missing file -> clear errors, no crash **PASS**
6. `BinaryRecordDeserializer.try_deserialize_into(PackedByteArray(), ...)` -> engine error `Parameter "data" is null`, still returns ok **FAIL** (bug 8)

## SQLite

### Dock steps

1. Select a `.db`, `.sqlite`, `.sqlite3` or `.db3` file in the FileSystem dock -> the Data Tables dock opens with tabs Rows / SQL / Keys, tables and views in the side bar **PASS**

![SQLite dock](images/Data-Formats-Playtest/pt-c-sqlite-2a-dock-opened.png)

2. Edit a cell -> the file shows `(*)` (pending edit) **PASS**

![Pending edit](images/Data-Formats-Playtest/pt-c-sqlite-2d-cell-edited-pending.png)

3. Save -> the file changes (checked with a second connection) **PASS**

![Saved](images/Data-Formats-Playtest/pt-c-sqlite-2f-saved.png)

4. Undo / redo, add row, rename table, add column, edit table, delete view -> work; a foreign-key-protected delete is refused with a message **PASS**
5. `Database > Revert Pending Edits` -> value restored, but `(*)` and the Undo button stay **FAIL** (bug 11)
6. SQL tab: `SELECT` via Run Query -> result grid, limit `The first 1000 rows.`, Ctrl+Enter works **PASS**

![SQL query](images/Data-Formats-Playtest/pt-c-sqlite-4a-select.png)

7. SQL tab: bad query -> message `near "SELEC": syntax error`; the old result header stays **PASS** (UX note)

![Bad query](images/Data-Formats-Playtest/pt-c-sqlite-4b-bad-select.png)

8. Run SQL: CREATE, UPDATE, DROP, PRAGMA -> work; `BEGIN; ... COMMIT;` fails (bug 14) **FAIL**
9. Open a table with 100,000 rows -> paging `1-100 / 100,000` **PASS**

![100,000 rows](images/Data-Formats-Playtest/pt-c-sqlite-8a-big-table-100000-rows.png)

10. Open a garbage, empty or truncated `.sqlite` -> the dock shows only the generic empty text; the error is only in the Inspector **FAIL** (UX)

![Garbage file](images/Data-Formats-Playtest/pt-c-sqlite-2j-broken-garbage.png)

11. Table > Save Table As... / New Table... to `res://*.sqlite` -> `Databases in res:// are read-only` **FAIL** (bug 9); to `user://` -> `Saved 3 rows` **PASS**

![Save Table As to res://](images/Data-Formats-Playtest/pt-c-sqlite-6b-save-table-as-csv-to-sqlite.png)

### Script steps

1. `SQLiteSerializer.serialize_to_table`, `try_`, `request_` (ERR_BUSY while a request holds the database) -> **PASS**
2. `deserialize_table`, `deserialize_table_into`, `try_` and `request_` forms, `build_on_worker`, `key` option -> round trip equal **PASS**
3. Nested table `items.effects` with `parent`, Dictionary of records, single object, empty array, HDR color, 400 nested items (write about 0.8 s, read about 0.7 s) -> **PASS**
4. Wrong table name, null, closed or read-only database, wrong affinity, missing inner table -> clear errors, no crash **PASS**
5. A table with a different layout read into `Array[Item]` -> returns ok with one default item **FAIL** (bug 10)
6. A second `SQLiteDatabase` on the same open file -> `unable to open database file` (does not say the file is in use) **FAIL** (UX)

## Export Data As / Import Data From and Save Table As

### Dock steps

1. Inspector > Resource menu > Export Data As... > JSON, INI, XML, TOML -> a file dialog, the file is written **PASS**

![Export dialog](images/Data-Formats-Playtest/pt-B-menu-3D-json-export-dialog.png)

2. Export Data As... > CSV or YAML -> the dialog accepts a path, nothing is written, no message **FAIL** (bug 2)
3. Import Data From... -> preview dialog (Property / Current Value / Imported Value, Import / Cancel); values are restored **PASS**

![Import preview](images/Data-Formats-Playtest/pt-B-menu-3G2-json-import-preview-window.png)

4. The Import Data From... confirm dialog has an empty label **FAIL** (bug 13)
5. Data Tables dock > Table > Save Table As... from a CSV table -> JSON, CSV, INI, XML, YAML, TOML written correctly **PASS**

![Save Table As](images/Data-Formats-Playtest/pt-d-csv-31-save-table-as-dialog.png)

The export and import dialogs have one filter per format and no option controls; only the Project Settings defaults apply.

## Not built yet

These are missing on purpose. They are not bugs.

- Editor menus **Serialize As** / **Deserialize From** (#867). The nearest equivalents are Inspector > Export Data As / Import Data From and Table > Save Table As. Dialog memory is not testable.
- **View Mode / Edit Mode** (#870). Docks are editable right away; "view" is opening a file, "edit" is changing a cell.
- **YAML editor support**: no dock, no `Open as Tree` / `Open as Table`, no `Export Data As > YAML`, no parse errors in the Script tab. The `YAML` resource class was removed in #853. The YAML API (`YAMLSerializer`, `YAMLDeserializer`) works.

## Bugs found

Most severe first.

| # | Format | What happens | Expected | Evidence |
|---|---|---|---|---|
| 1 | Binary Layout | `create_from_class(Array[Item])` builds the inner layout of an object list (`effects: Array[PtEffect]`) with only `parent`; `label` and `power` are dropped, `serialize` returns OK with a warning | all fields of the element class are in the inner layout | run C, B1 (SQLite stores the same data correctly) |
| 2 | CSV | `CSVOptions.header = false` does not round trip: 8 cells per line, 7 columns, `Invalid data` | round trip equal | runs A and D |
| 3 | CSV | an empty `PackedStringArray` comes back as `null` | `[]` | run D |
| 4 | JSON, INI, XML, TOML, CSV, YAML | Export Data As > CSV and > YAML write nothing and say nothing | file written, or a disabled entry with a reason | run D |
| 5 | SQLite | a table with another layout (`other(x, y)`) read into `Array[Item]` returns OK with one default item | an error | run D |
| 6 | CSV | a broken CSV in the Data Tables dock shows `No rows`, `0 columns`, `No issues` | the parse error | pt-a-csv-2h-broken-file-dock |
| 7 | XML | `serialize_to_file` names the root after the file, `serialize()` uses `<records>`; Export Data As uses `<resource>` and 2-space indent | one documented rule | run B |
| 8 | Binary | `try_deserialize_into(PackedByteArray(), ...)` prints `Parameter "data" is null` and returns ok | quiet error result | run D |
| 9 | SQLite | Save Table As / New Table to `res://*.db` fails; the dialog offers `res://` and the SQLite filter, the message names an API constant | dialog limited to `user://` for databases, or a hint | pt-c-sqlite-6b-save-table-as-csv-to-sqlite |
| 10 | Binary, SQLite | a wrong layout is accepted silently; `deserialize_table(db, "items", Item)` on 3 rows returns null with a hint that is hard to find | clear error | run D |
| 11 | SQLite | after Revert Pending Edits the `(*)` marker and Undo stay | marker cleared | run C, B4 |
| 12 | YAML | errors have no class prefix, say `(line 0)`, and the write error names `x.yaml.tmp`; broken YAML shows no error in the Script tab | same style as the other formats | run B |
| 13 | all | the Import Data From... confirm dialog has an empty label | says what is replaced | run D |
| 14 | SQLite | `BEGIN; CREATE TABLE ...; COMMIT;` in Run SQL fails with `cannot start a transaction within a transaction` | accepted, as the dock text promises | run C, B5 |
| 15 | JSON, CSV, INI, XML, TOML | `deserialize` of a list into an object type says `An object needs a dictionary of values` without a hint to ask for an Array | hint to use an Array type | run A |
| 16 | INI | a single object cannot be read back with `deserialize(text, Item)` | round trip like the other formats | run D |
| 17 | API | `try_deserialize_from_file` is missing in CSV, INI, XML, TOML; `deserialize(text)` needs `type` in INI, XML, TOML | same API in all formats | run D |
| 18 | all | `request_deserialize_from_file_into(broken file)` ends with `state=3, error=43` but `is_finished()` stays false | documented, or finished on error | run A |
| 19 | CSV | duplicate header `a,a,b`: data of the row dropped with an engine ERROR | clear message | run A |
| 20 | CSV | Save Table As from a CSV table writes every value as string (`"hp": "100"`) | numbers stay numbers, or documented | run A |
| 21 | XML, TOML | a nested object typed by a preloaded script constant (no `class_name`) deserializes as plain `Resource` with values dropped, no error | an error or a working object | run B |
| 22 | XML | intermittent: once in 5 runs the dock tree had only the file row after `Open as Tree` | always filled | run B |
| 23 | SQLite | `db.close()` while a request holds the database prints an ERROR (documented) | no ERROR for a normal call | run C, B6 |
| 24 | SQLite | the file dialog filter lacks `.db3`; saving as `.db3` fails | `.db3` offered | run C, B3 |
| 25 | all | opening a `.yaml` keeps the old dock content and prints `No loader found for resource` | no stale dock, no loader error | run D |
| 26 | all | a dock save rewrites the layout (JSON 2-space indent, XML declaration and 2 spaces, INI/TOML spacing) | noted in the guide | run D |

## UI/UX notes

- The side bar of the docks is narrow: file names show as `ed_js`, `dkba`, `new.`; elide in the middle or widen it.
- Every loaded data file shows a `Resource (1 change)` group in the Inspector although nothing changed.
- The Inspector says `2 rows` for a file where the dock says `1 / 1 rows`; the Indent field is empty, labels are cut (`Space After C`).
- The Script tab keeps showing a previously opened file while the dock and Inspector show another one. The tab title shows `[empty]`.
- The dock row counts only direct rows (`root (0 rows)` while items has 2).
- A top-level scalar JSON or an empty CSV opens with an empty grid and no hint; an empty CSV has no way to add the first column.
- SQLite: a bare `<empty>` with a folder icon in the toolbar centre; the SQL grid keeps old rows after a statement without rows; the status says "1 rows."; the Inspector lists tables but not views.
- Window 1100x700 is usable but the status bar is clipped; at 1024x620 the Inspector clips labels.

![Small window](images/Data-Formats-Playtest/pt-d-json-31-small-editor-window.png)

- Plain action names (`Set Cell`, `Insert Row`) are printed to the Output tab.
- Export Data As > CSV is disabled with a tooltip reason (good). The import preview dialog is clear.
- Keyboard shortcuts (Ctrl+Z, Insert) with synthetic key events were inconclusive: check by hand with a real keyboard.

## Open questions

- YAML comments in the Data Tree dock: not testable, the dock cannot open YAML. By code reading, comments outside the edited key stay and comments inside are lost; a build with a YAML dock must confirm.
- Is a failed `LoadRequest` meant to stay `is_finished() == false`?
- Should Export Data As / Import Data From get option controls (#867)?
- Does `New Text File...` need `*.csv` and `*.tsv` in its list?

## Measurements

| What | Expected | Measured |
|---|---|---|
| SQLite dock, 100,000 rows | opens without freeze, paged | opens, `1-100 / 100,000` |
| SQLite, 5,000-row SQL result | no freeze | no freeze |
| SQLite, 400 nested items | not measured baseline | write about 0.8 s, read about 0.7 s (editor) |
| JSON/CSV, 554 rows | not measured baseline | opens in 0.4 to 0.5 s |

All other values: not measured. Machine: Windows 11 developer PC, editor build `target=editor` with Mono (`truely-godot-engine` aabaee26f9 or the build just before).
