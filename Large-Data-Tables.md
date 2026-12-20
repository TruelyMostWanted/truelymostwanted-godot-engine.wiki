# Large data tables

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#551](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/551)

Open a table file that is too large for memory, one page at a time: [DataTableView](Class-DataTableView).

<!-- toc -->
**Contents**

1\. [When to use it](#when-to-use-it)<br>
2\. [How it works](#how-it-works)<br>
3\. [Open a file and show a page](#open-a-file-and-show-a-page)<br>
4\. [Sort and filter](#sort-and-filter)<br>
5\. [Edit and save](#edit-and-save)<br>
6\. [The memory budget](#the-memory-budget)<br>
7\. [In the container](#in-the-container)<br>
8\. [In the Data Tables dock](#in-the-data-tables-dock)<br>
9\. [Platforms](#platforms)<br>
10\. [Measurements](#measurements)<br>
11\. [Further](#further)
<!-- /toc -->

## When to use it

- A CSV or JSON file has hundreds of thousands of rows. As a `DataTable` it would take far more memory than the file.
- The Web export and mobile have little memory: the budget there is 64 MB.
- You still want to scroll, sort and filter it. A `.gdtable` file can also be edited and saved back; a CSV or JSON file is read-only in a view.

`DataTableContainer.load_table()` decides for you: a file whose estimate is above `filesystem/data_tables/memory_budget_mb` opens as a view (`container.is_paged()`). Use `DataTableView` yourself in tools and games that read big data files.

## How it works

1. `open()` indexes the file in the background (a worker thread; on the Web a few milliseconds per frame).
2. `table` holds the rows of the current `page` (1000 rows by default; a page seeks to the nearest index entry, every 1024th row, before its first row).
3. `sort()` and `filter()` scan the whole file once and keep a list of row ids (4 bytes per row).
4. Edits of a `.gdtable` file are kept in a change list and written by `save()`: the rows are streamed through the writer into a temporary file that replaces it.

Pageable: CSV, JSON and binary tables in the rows layout. Other formats return `ERR_UNAVAILABLE` from `open()`: read them with their deserializer, or with the reader of their module ([INIReader](Class-INIReader), [XMLReader](Class-XMLReader), [YAMLReader](Class-YAMLReader), [TOMLReader](Class-TOMLReader)).

A CSV or JSON file is paged, sorted, filtered and searched, but never edited: its edit methods and `save()` return `ERR_UNAVAILABLE` and `is_read_only()` is `true`. To edit a large text file, raise the memory budget, or read it with its deserializer and write it with its serializer.

## Open a file and show a page

GDScript:

```gdscript
var view := DataTableView.new()
view.open("user://items.csv")
while view.is_loading():
    await get_tree().process_frame
$DataTableGrid.table = view.get_table()
view.page = 3 # Refills the table with rows 3072 to 4095.
```

C#:

```csharp
var view = new DataTableView();
view.Open("user://items.csv");
while (view.IsLoading())
{
    await ToSignal(GetTree(), SceneTree.SignalName.ProcessFrame);
}
GetNode<DataTableGrid>("DataTableGrid").Table = view.GetTable();
view.Page = 3;
```

C++ (GDExtension):

```cpp
Ref<DataTableView> view;
view.instantiate();
view->open("user://items.csv");
// state_changed(STATE_READY) tells that the first page is in the table.
view->set_page(3);
```

The grid follows the table's own signals: the same `DataTable` is cleared and refilled. Set `DataTableGrid.row_number_offset` to `page * page_size` to show the real row numbers (`DataTableContainer` does).

## Sort and filter

```gdscript
view.sort(2, DataTable.SORT_ORDER_DESCENDING) # The whole file, by column 2.
view.filter("sword", -1, false)               # Any column, ignoring case.
```

- Both start a scan in the background; `state_changed` and `progressed` report it, the page is refilled at the end and shows page 0.
- A new `sort()` or `filter()` stops a running scan.
- The order is the order of `DataTable.get_sorted_rows()`: absent cells last, equal values in the order of the file, strings by code point. Long strings are compared by their first 8 bytes first; rows that tie are read again and compared in full.
- `sort(-1)` and `filter("")` restore the file order.

## Edit and save

A `.gdtable` file can be edited:

```gdscript
view.open("user://items.gdtable")
view.set_cell(5, 1, 42)                      # A row of the page.
var id := view.insert_row(2, { "name": "New" })
var removed := view.remove_rows(PackedInt32Array([5, 6]))
view.save()                                  # Writes the file, then indexes it again.
```

- Edits of a `.gdtable` view are kept until `save()`. The page shows them at once; the order of a sorted view changes with the next scan.
- Rows have ids: the rows of the file are `0..N-1`, rows inserted later get `N, N+1, ...`. `get_row_id(page_row)` gives the id.
- `save()` renumbers the rows (`get_generation()` grows). `translate_row_id(id, generation)` gives the id an older id has now, so an undo history that holds ids stays valid. A removed and saved row has no id (`-1`); after you bring it back with `insert_row_at()`, `register_row_alias(old_id, generation, new_id)` connects the ids again.
- `save()` writes on the calling thread, row by row (no whole file in memory). It writes a hidden file next to the file (`.name.view-save.ext`) and puts it in place of the file; if that fails the file stays as it was. On the Web the file must be in `user://`; a `res://` file is read-only.
- The sort and the filter stay across a save: the view applies them to the saved file (state `Scanning` after the indexing).
- `cancel()` of a sort or filter scan, and a scan that fails, leave the page, the sort and the filter as they were before the scan. If the indexing fails, the state is `STATE_ERROR`: the view has no rows and no save; `close()` it.
- Without threads (Web) the end of a scan (sorting the keys, 10 million rows: seconds) runs in one frame.

## The memory budget

| Setting | Default |
|---|---|
| `filesystem/data_tables/memory_budget_mb` | 256 (`.web` and `.mobile`: 64; 0 = never page) |

`DataTableView.needs_view(path)` is true when the file is pageable and its estimate (file size times 8 for text, times 3 for binary) is above the budget. The cost of a view is the page (about 1 MB), 4 bytes per row for the row ids and, during a scan, 13 bytes per row for the sort keys.

## In the container

`DataTableContainer.load_table()` shows a paged file in the grid: the paging bar goes to the view (page size 1000; the **All** item is disabled), a click on a column title sorts the whole file, the search field filters the whole file 0.3 s after the last key, and the status line shows `Indexing`, `Scanning` and `paged: 3.2 GB over the 256 MB budget`. For a `.gdtable` file, cell edits, pasted cells, added and removed rows go to the view; a CSV or JSON file stays read-only. Renaming, retyping, inserting and removing columns are off.

![Paged CSV grid](https://raw.githubusercontent.com/wiki/TruelyMostWanted/truelymostwanted-godot-engine/images/Large-Data-Tables/csv_01_paged_grid.png)

![Sorted ascending, arrow on the column title](https://raw.githubusercontent.com/wiki/TruelyMostWanted/truelymostwanted-godot-engine/images/Large-Data-Tables/csv_03_sorted_asc_arrow.png)

![Filter active on the whole file](https://raw.githubusercontent.com/wiki/TruelyMostWanted/truelymostwanted-godot-engine/images/Large-Data-Tables/csv_05_filter_active.png)

## In the Data Tables dock

The Data Tables dock does not page a file: it shows a file as a table, in View Mode or Edit Mode. See [Data docks](Data-Docks) and [Data Tables](Data-Tables#load-large-tables-in-the-background) for large files in the editor.

## Platforms

- All platforms. Without threads (Web) the scans run for 4 ms per frame: a sort of a million rows takes seconds of frames, the application stays responsive. The final sort of the keys runs in one piece.
- Files in `res://` and the PCK are read-only: `save()` needs `user://`.

## Measurements

Machine: AMD Ryzen 9 9900X, Windows 11. Build: editor (`module_mono_enabled=yes tests=yes`, no LTO), headless, median of 5 runs. Data: 1M rows x 10 columns; CSV 71.1 MB, JSON 120.1 MB.

| Case | Expected | Measured CSV | Measured JSON |
|---|---|---|---|
| Memory after index (static) | < 64 MB | 0.34 MB | 0.34 MB |
| Memory after index (process private, first run) | < 64 MB | 3.9 MB | 3.7 MB |
| Index 1M rows (`STATE_READY`) | < 3 s | 1765 ms | 638 ms |
| Page fetch, `page = n` | < 50 ms | 4.0 ms | 3.0 ms |
| Next page, `page + 1` | < 50 ms | 3.7 ms | 2.6 ms |
| Sort by an INT column | < 2 s | 1915 ms | 813 ms |
| Sort by a String column | < 2 s | 4152 ms (accepted deviation) | 1867 ms |
| Filter, one column | < 2 s | not measured | not measured |
| Save with 1,000 edits | < 5 s | not measured | not measured |

- The String sort on CSV is above the target: the CSV reader parses the file again in each tie-refine pass; 4 s for a million rows was accepted.
- These numbers come from 0.3.2. The CSV and JSON rows now go through the row cursor of the csv and json modules; they were not measured again for 0.3.3 (the JSON jump and full read are slower than the old byte scanner).
- Web export: not measured (no web build).

## Further

- [Class DataTableView](Class-DataTableView), [Data tables](Data-Tables), [Data table grid](Data-Table-Grid), [DataTableReader](Class-DataTableReader).
