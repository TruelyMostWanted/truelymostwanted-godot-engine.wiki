# DataTableView

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/551)

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A page of a table file that is too large to load whole.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
5\. [Enumerations and constants](#enumerations-and-constants)<br>
6\. [Method Descriptions](#method-descriptions)<br>
&emsp;6.1\. [open](#open)<br>
&emsp;6.2\. [sort / filter](#sort--filter)<br>
&emsp;6.3\. [set_cell / insert_row / remove_rows](#set_cell--insert_row--remove_rows)<br>
&emsp;6.4\. [save](#save)<br>
&emsp;6.5\. [translate_row_id](#translate_row_id)<br>
7\. [Measurements](#measurements)<br>
8\. [Example](#example)<br>
9\. [Guides](#guides)<br>
10\. [Planned Changes](#planned-changes)<br>
&emsp;10.1\. [Version 0.4.0](#version-040)
<!-- /toc -->

## Description

`DataTableView` shows a table file, such as a CSV with a million rows, one page at a time. It indexes the file in the background, reads the rows of the current `page` into one [DataTable](Class-DataTable) (`get_table()`) and sorts and filters the whole file by scanning one column. Memory use is the page, 4 bytes per row for the row ids and, while a scan runs, one sort key per row.

A table is paged when its estimated size as a `DataTable` is above the project setting `filesystem/data_tables/memory_budget_mb` (`needs_view()`). [DataTableContainer](Class-DataTableContainer).`load_table()` checks it for you. Guide: [Large data tables](Large-Data-Tables).

Pageable formats: CSV, JSON and binary tables in the rows layout (`is_pageable()`).

## Properties

| Version | Type | Name |
|---|---|---|
| 0.3.0 | int | `page` = 0 |
| 0.3.0 | int | `page_size` = 1000 |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | void | `cancel()` |
| 0.3.0 | void | `clear_history()` |
| 0.3.0 | void | `close()` |
| 0.3.0 | Error | `erase_cell(page_row: int, column: int)` |
| 0.3.0 | int | `estimate_table_bytes(path: String)` static |
| 0.3.0 | Error | `filter(text: String, column: int = -1, case_sensitive: bool = false)` |
| 0.3.0 | int | `find_view_row(row_id: int)` const |
| 0.3.0 | String | `get_filter_text()` const |
| 0.3.0 | int | `get_generation()` const |
| 0.3.0 | int | `get_memory_budget()` static |
| 0.3.0 | int | `get_page_count()` const |
| 0.3.0 | String | `get_path()` const |
| 0.3.0 | float | `get_progress()` const |
| 0.3.0 | int | `get_row_count()` const |
| 0.3.0 | int | `get_row_id(page_row: int)` const |
| 0.3.0 | Dictionary | `get_row_values(row_id: int)` |
| 0.3.0 | int | `get_sort_column()` const |
| 0.3.0 | DataTable.SortOrder | `get_sort_order()` const |
| 0.3.0 | State | `get_state()` const |
| 0.3.0 | DataTable | `get_table()` const |
| 0.3.0 | int | `insert_row(page_row: int, values: Dictionary = {})` |
| 0.3.0 | int | `insert_row_at(view_row: int, values: Dictionary)` |
| 0.3.0 | bool | `is_loading()` const |
| 0.3.0 | bool | `is_modified()` const |
| 0.3.0 | bool | `is_pageable(path: String, options: SerializerOptions = null)` static |
| 0.3.0 | bool | `needs_view(path: String, options: SerializerOptions = null)` static |
| 0.3.0 | Error | `open(path: String, options: SerializerOptions = null, schema: DataTableSchema = null)` |
| 0.3.0 | void | `register_row_alias(row_id: int, generation: int, new_id: int)` |
| 0.3.0 | PackedInt32Array | `remove_rows(page_rows: PackedInt32Array)` |
| 0.3.0 | Error | `restore_rows(row_ids: PackedInt32Array, view_rows: PackedInt32Array)` |
| 0.3.0 | Error | `save()` |
| 0.3.0 | Error | `set_cell(page_row: int, column: int, value: Variant)` |
| 0.3.0 | Error | `set_row_cell(row_id: int, column: int, value: Variant, present: bool = true)` |
| 0.3.0 | Error | `sort(column: int, order: DataTable.SortOrder = ASCENDING)` |
| 0.3.0 | int | `translate_row_id(row_id: int, generation: int)` const |

## Signals

- `state_changed(state: int)`: the state changed (`STATE_CLOSED`, `STATE_INDEXING`, `STATE_READY`, `STATE_SCANNING`, `STATE_ERROR`). After a scan, `STATE_READY` means the page table holds the rows.
- `progressed(progress: float)`: every frame while the file is indexed or scanned.

## Enumerations and constants

- `State`: `STATE_CLOSED = 0`, `STATE_INDEXING = 1`, `STATE_READY = 2`, `STATE_SCANNING = 3`, `STATE_ERROR = 4` (the indexing failed: no rows, edits or save; call `close()`).
- `DEFAULT_PAGE_SIZE = 1000`, `FILTER_ALL_COLUMNS = -1`.

## Method Descriptions

### open

Opens the file and starts indexing it in the background. Returns `ERR_UNAVAILABLE` if the format cannot be paged (load it with `DataTable.load()`), `ERR_FILE_NOT_FOUND` for a missing file.

### sort / filter

Scan the whole file in the background and show page 0 when the scan ends. `ERR_BUSY` while the file is indexed. `sort(-1)` and `filter("")` restore the file order.

### set_cell / insert_row / remove_rows

Edits by page row. `ERR_BUSY` while a scan runs. `insert_row()` inserts before a page row and returns the row id; `remove_rows()` returns the row ids; `restore_rows()` brings them back (undo).

### save

Streams the file and the edits row by row (the binary format too: no whole file in memory, any size) into a hidden temporary file next to it (`.name.view-save.ext`), moves the old file aside and puts the new one in its place (a failed move gives the old file back), then indexes the file again. The edits are gone and the row ids are renumbered (`get_generation()` + 1). The sort and the filter stay and are applied to the saved file (state `STATE_SCANNING` after the indexing). Writes on the calling thread.

### translate_row_id

The id that a row id of an older generation has now, or `-1` if the row is not in the file. `register_row_alias()` connects the old id of a row that was removed and saved to the id it got when an undo brought it back.

## Measurements

Machine: AMD Ryzen 9 9900X, Windows 11. Build: editor (`module_mono_enabled=yes tests=yes`, no LTO), headless, median of 5 runs. Data: 1M rows x 10 columns, CSV 71.1 MB.

| Case | Expected | Measured CSV |
|---|---|---|
| Memory after index (static) | < 64 MB | 0.34 MB |
| Index 1M rows (`STATE_READY`) | < 3 s | 1765 ms |
| Page fetch, `page = n` | < 50 ms | 4.0 ms |
| Sort by an INT column | < 2 s | 1915 ms |
| Sort by a String column | < 2 s | 4152 ms (accepted deviation) |

Web export: not measured (no web build).

## Example

GDScript:

```gdscript
var view := DataTableView.new()
view.open("user://items.csv")
while view.is_loading():
    await get_tree().process_frame
$DataTableGrid.table = view.table
view.sort(2, DataTable.SORT_ORDER_DESCENDING)
view.set_cell(5, 1, 42)
view.save()
```

C#:

```csharp
var view = new DataTableView();
view.Open(path: "user://items.csv");
view.Sort(column: 2, order: DataTable.SortOrder.Descending);
view.SetCell(pageRow: 5, column: 1, value: 42);
view.Save();
```

C++ (GDExtension):

```cpp
Ref<DataTableView> view;
view.instantiate();
view->open("user://items.csv");
view->sort(2, DataTable::SORT_ORDER_DESCENDING);
view->set_cell(5, 1, 42);
view->save();
```

## Guides

- [Large data tables](Large-Data-Tables)

## Planned Changes

### Version 0.4.0

Features: [#919](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919) (Frozen). When a feature is released, its rows and texts move into the sections above.

#### Feature #919

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#919](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/919)

- **Does:** reads one page of a large CSV, JSON or Parquet file, sorts and filters the whole file.
- **Does not:** change or save the file. The Tables dock keeps unsaved rows itself, a game uses the serializer.

No new names. The calls for pages, sorting and filtering exist already.

- **First page at once:** after `open()` the first page is in `get_table()` as soon as its rows are read. The view is still in `STATE_INDEXING` then.
- **While it counts:** `get_row_count()` and `get_page_count()` give what was found so far and grow. `page` can go to every page found so far.
- **Read-only:** the calls that change or save go away with [#915](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/915), before this version.
- **Tables dock:** it opens CSV and JSON files above their size limit with a view of 1000 rows a page. The limit is in [EditorSettings](Class-EditorSettings). A `.parquet` file ([#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)) has no limit there, the dock always pages it.
- **JSON:** a view needs a list at the top of the file. A file with several tables is not paged.

On invalid input:

- `page` beyond the rows found so far: an error, the page stays.
- A broken row: `STATE_ERROR`, the error names the line. The rows read before stay in `get_table()`.
- A `null` or another value that is no object between the rows of a JSON file is a broken row too, not the end of the file.
- `sort()` or `filter()` while the file is counted: `ERR_BUSY`, as today.
- YAML, TOML, INI, XML or a JSON file without a list at the top: `open()` returns `ERR_UNAVAILABLE`, as today.

**GDScript**
```gdscript
var view := DataTableView.new()
view.state_changed.connect(func(_state): $Pages.text = "%d pages" % view.get_page_count())
if view.open("user://items.csv") == OK:
	$Grid.table = view.get_table()  # fills itself
```

**C#**
```csharp
var view = new DataTableView();
view.StateChanged += _ => GetNode<Label>(path: "Pages").Text = $"{view.GetPageCount()} pages";
if (view.Open(path: "user://items.csv") == Error.Ok)
{
    GetNode<DataTableGrid>(path: "Grid").Table = view.GetTable();  // fills itself
}
```

##### Decisions
- **Does the view get calls for editing CSV and JSON?** No. The view stays a reader, the dock does the rest. (decided by the agent, 2026-12-19)
- **Are binary files paged too?** Not in this version, they keep their size limit. (decided by the agent, 2026-12-19)
- **Are Parquet files paged?** Yes, always ([#916](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/916)). The dock changes them in Edit Mode, Save writes the whole file group by group, a file with a column that cannot be read is view only. (decided by me, 2026-12-20)
