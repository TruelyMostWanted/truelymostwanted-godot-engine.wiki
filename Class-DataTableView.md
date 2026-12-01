# DataTableView

**Inherits:** [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

A page of a table file that is too large to load whole.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
5\. [Enumerations and constants](#enumerations-and-constants)<br>
6\. [Method descriptions](#method-descriptions)<br>
&emsp;6.1\. [open](#open)<br>
&emsp;6.2\. [sort / filter](#sort--filter)<br>
&emsp;6.3\. [set_cell / insert_row / remove_rows](#set_cell--insert_row--remove_rows)<br>
&emsp;6.4\. [save](#save)<br>
&emsp;6.5\. [translate_row_id](#translate_row_id)<br>
7\. [Example](#example)<br>
8\. [Measurements](#measurements)
<!-- /toc -->

## Description

`DataTableView` shows a table file, such as a CSV with a million rows, one page at a time. It indexes the file in the background, reads the rows of the current `page` into one [DataTable](Class-DataTable) (`get_table()`) and sorts and filters the whole file by scanning one column. Memory use is the page, 4 bytes per row for the row ids and, while a scan runs, one sort key per row.

A table is paged when its estimated size as a `DataTable` is above the project setting `application/data_tables/memory_budget_mb` (`needs_view()`). [DataTableContainer](Class-DataTableContainer).`load_table()` checks it for you. Guide: [Large data tables](Large-Data-Tables).

Pageable formats: CSV, JSON and binary tables in the rows layout (`is_pageable()`).

## Properties

| Type | Name | Default |
|---|---|---|
| int | `page` | 0 |
| int | `page_size` | 1000 |

## Methods

| Returns | Method |
|---|---|
| void | `cancel()` |
| void | `clear_history()` |
| void | `close()` |
| Error | `erase_cell(page_row: int, column: int)` |
| int | `estimate_table_bytes(path: String)` static |
| Error | `filter(text: String, column: int = -1, case_sensitive: bool = false)` |
| int | `find_view_row(row_id: int)` const |
| String | `get_filter_text()` const |
| int | `get_generation()` const |
| int | `get_memory_budget()` static |
| int | `get_page_count()` const |
| String | `get_path()` const |
| float | `get_progress()` const |
| int | `get_row_count()` const |
| int | `get_row_id(page_row: int)` const |
| Dictionary | `get_row_values(row_id: int)` |
| int | `get_sort_column()` const |
| DataTable.SortOrder | `get_sort_order()` const |
| State | `get_state()` const |
| DataTable | `get_table()` const |
| int | `insert_row(page_row: int, values: Dictionary = {})` |
| int | `insert_row_at(view_row: int, values: Dictionary)` |
| bool | `is_loading()` const |
| bool | `is_modified()` const |
| bool | `is_pageable(path: String, options: SerializerOptions = null)` static |
| bool | `needs_view(path: String, options: SerializerOptions = null)` static |
| Error | `open(path: String, options: SerializerOptions = null, schema: DataTableSchema = null)` |
| void | `register_row_alias(row_id: int, generation: int, new_id: int)` |
| PackedInt32Array | `remove_rows(page_rows: PackedInt32Array)` |
| Error | `restore_rows(row_ids: PackedInt32Array, view_rows: PackedInt32Array)` |
| Error | `save()` |
| Error | `set_cell(page_row: int, column: int, value: Variant)` |
| Error | `set_row_cell(row_id: int, column: int, value: Variant, present: bool = true)` |
| Error | `sort(column: int, order: DataTable.SortOrder = ASCENDING)` |
| int | `translate_row_id(row_id: int, generation: int)` const |

## Signals

- `state_changed(state: int)`: the state changed (`STATE_CLOSED`, `STATE_INDEXING`, `STATE_READY`, `STATE_SCANNING`, `STATE_ERROR`). After a scan, `STATE_READY` means the page table holds the rows.
- `progressed(progress: float)`: every frame while the file is indexed or scanned.

## Enumerations and constants

- `State`: `STATE_CLOSED = 0`, `STATE_INDEXING = 1`, `STATE_READY = 2`, `STATE_SCANNING = 3`, `STATE_ERROR = 4` (the indexing failed: no rows, edits or save; call `close()`).
- `DEFAULT_PAGE_SIZE = 1000`, `FILTER_ALL_COLUMNS = -1`.

## Method descriptions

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
view.Open("user://items.csv");
view.Sort(2, DataTable.SortOrder.Descending);
view.SetCell(5, 1, 42);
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
