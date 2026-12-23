# DataTableContainer

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#527](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/527) [#923](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/923)

**Inherits:** [Container](https://docs.godotengine.org/en/stable/classes/class_container.html)

A [DataTableGrid](Class-DataTableGrid) with a toolbar, a search field at the end of its last line, a status bar and an empty-state text.

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [load_finished(error: `int`)](#load_finishederror-int)<br>
&emsp;4.2\. [load_progressed(progress: `float`)](#load_progressedprogress-float)<br>
&emsp;4.3\. [redo_requested()](#redo_requested)<br>
&emsp;4.4\. [undo_requested()](#undo_requested)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum ToolbarButton (bitfield)](#enum-toolbarbutton-bitfield)<br>
6\. [Theme Properties](#theme-properties)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [editable](#editable)<br>
&emsp;7.2\. [page](#page)<br>
&emsp;7.3\. [page_size](#page_size)<br>
&emsp;7.4\. [search_visible](#search_visible)<br>
&emsp;7.5\. [status_bar_visible](#status_bar_visible)<br>
&emsp;7.6\. [table](#table)<br>
&emsp;7.7\. [toolbar_buttons](#toolbar_buttons)<br>
&emsp;7.8\. [toolbar_visible](#toolbar_visible)<br>
&emsp;7.9\. [undo_redo](#undo_redo)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [_get_status_text](#_get_status_text)<br>
&emsp;8.2\. [cancel_load](#cancel_load)<br>
&emsp;8.3\. [get_grid](#get_grid)<br>
&emsp;8.4\. [get_load_progress](#get_load_progress)<br>
&emsp;8.5\. [get_page_count](#get_page_count)<br>
&emsp;8.6\. [get_status_bar](#get_status_bar)<br>
&emsp;8.7\. [get_toolbar](#get_toolbar)<br>
&emsp;8.8\. [get_view](#get_view)<br>
&emsp;8.9\. [is_loading](#is_loading)<br>
&emsp;8.10\. [is_paged](#is_paged)<br>
&emsp;8.11\. [load_table](#load_table)<br>
&emsp;8.12\. [set_empty_text](#set_empty_text)<br>
&emsp;8.13\. [set_redo_enabled](#set_redo_enabled)<br>
&emsp;8.14\. [set_status_message](#set_status_message)<br>
&emsp;8.15\. [set_undo_enabled](#set_undo_enabled)<br>
&emsp;8.16\. [update_status](#update_status)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Description

`DataTableContainer` lays out the parts a table usually needs around a [DataTableGrid](Class-DataTableGrid): a toolbar (add row, remove rows, undo, redo and your own buttons), a search field that filters the grid, the grid, a status bar ("12 / 340 rows, 2 selected", a message and a paging bar) and a text that is shown while the table has no rows. The parts are internal children (not saved in scenes); use `get_grid()`, `get_toolbar()` and `get_status_bar()` to reach them.

**Editing:** the container applies edits itself unless the grid's `DataTableGrid.commit_edits` is `false`. Without `undo_redo` the grid writes cells and columns and the container adds and removes rows. With `undo_redo` the container records every cell, paste, row and column edit as one undo step and turns `DataTableGrid.commit_edits` off while the history is set. Without a history and with `DataTableGrid.commit_edits` turned off, nothing is changed: the container only emits `undo_requested` and `redo_requested`, and the owner (for example a dock with its own history) answers the grid's signals (`DataTableGrid.row_add_requested`, `DataTableGrid.rows_removal_requested`, `DataTableGrid.column_edit_requested`).

**Paging:** `page_size` cuts the grid to pages of that many rows and the paging bar at the right of the status bar steps through them: first, previous, the shown range ("101-200 / 100,000"), next, last, and a list of page sizes (100, 500, 1000, All). Every table starts with pages of 100 rows, whatever its size, because showing every row of a large table freezes the editor; `0` ("All" in the list) shows all rows when it is set on purpose. Sorting and filtering cover the whole table; the selection stays in table rows across pages. `Ctrl + Page Down` and `Ctrl + Page Up` in the grid step pages (not past the last page). The bar is hidden while the table has 100 rows or fewer. `Ctrl + A` selects every row of the table, not only the shown page, and `Delete` or **Remove Rows** with selected rows on other pages asks first. When the status bar is too narrow, the page size list goes first, then first and last; the previous and next buttons and the range stay. The status text and the message clip with an ellipsis (the tooltip shows the whole text) and never widen the container.

**Keys:** `Ctrl + F` focuses the search field, `Ctrl + G` asks for a row number and selects that row (as shown in the grid), `Ctrl + Z` undoes and `Ctrl + Shift + Z` (or `Ctrl + Y`) redoes. Undo and redo use the `ui_undo` and `ui_redo` input actions. The keys work while the focus is inside the container; all of them are left to a text field that has the focus. Controls you add as children of the container are not laid out; add them to `get_toolbar()` or `get_status_bar()`.

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `bool` | [editable](#editable) | `true` |
| 0.3.0 | `int` | [page](#page) | `0` |
| 0.3.0 | `int` | [page_size](#page_size) | `100` |
| 0.3.0 | `bool` | [search_visible](#search_visible) | `true` |
| 0.3.0 | `bool` | [status_bar_visible](#status_bar_visible) | `true` |
| 0.3.0 | `DataTable` | [table](#table) |  |
| 0.3.0 | `ToolbarButton` | [toolbar_buttons](#toolbar_buttons) | `3` |
| 0.3.0 | `bool` | [toolbar_visible](#toolbar_visible) | `true` |
| 0.3.0 | `UndoRedo` | [undo_redo](#undo_redo) |  |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `String` | [_get_status_text](#_get_status_text)() virtual const |
| 0.3.0 | `void` | [cancel_load](#cancel_load)() |
| 0.3.0 | `DataTableGrid` | [get_grid](#get_grid)() const |
| 0.3.0 | `float` | [get_load_progress](#get_load_progress)() const |
| 0.3.0 | `int` | [get_page_count](#get_page_count)() const |
| 0.3.0 | `HBoxContainer` | [get_status_bar](#get_status_bar)() const |
| 0.3.0 | `HFlowContainer` | [get_toolbar](#get_toolbar)() const |
| 0.3.0 | `DataTableView` | [get_view](#get_view)() const |
| 0.3.0 | `bool` | [is_loading](#is_loading)() const |
| 0.3.0 | `bool` | [is_paged](#is_paged)() const |
| 0.3.0 | `Error` | [load_table](#load_table)(path: `String`, layout: `DataLayout` = `null`) |
| 0.3.0 | `void` | [set_empty_text](#set_empty_text)(text: `String`) |
| 0.3.0 | `void` | [set_redo_enabled](#set_redo_enabled)(enabled: `bool`) |
| 0.3.0 | `void` | [set_status_message](#set_status_message)(text: `String`) |
| 0.3.0 | `void` | [set_undo_enabled](#set_undo_enabled)(enabled: `bool`) |
| 0.3.0 | `void` | [update_status](#update_status)() |

## Signals

### load_finished(error: `int`)

Emitted when `load_table()` ends: `OK` when all rows are loaded, `ERR_SKIP` when cancelled with `cancel_load()` (`ERR_CANCELED` if `application/run/specific_errors` is on), or the read error. The rows read before an error or a cancel stay in `table`.

### load_progressed(progress: `float`)

Emitted after each chunk of rows of `load_table()`, with the progress from `0.0` to `1.0` (see `get_load_progress()`).

### redo_requested()

Emitted by `Ctrl + Shift + Z` and the redo button when there is no `undo_redo`; the owner answers with its own history.

### undo_requested()

Emitted by `Ctrl + Z` and the undo button when there is no `undo_redo`; the owner answers with its own history.

## Enumerations

### enum ToolbarButton (bitfield)

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `TOOLBAR_ADD_ROW` | 1 | The toolbar button that adds a row after the selected cell. |
| 0.3.0 | `TOOLBAR_REMOVE_ROWS` | 2 | The toolbar button that removes the selected rows. |
| 0.3.0 | `TOOLBAR_UNDO` | 4 | The toolbar button that undoes the last edit. |
| 0.3.0 | `TOOLBAR_REDO` | 8 | The toolbar button that redoes an undone edit. |

## Theme Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `int` | `separation` | `4` | The distance between the toolbar, the grid and the status bar. |
| 0.3.0 | `StyleBox` | `panel` |  | The background of the container; its margins surround the parts. |

## Property Descriptions

### editable
`bool` **editable** = `true`
- `void set_editable(value: bool)`
- `bool is_editable()`

Forwarded to `DataTableGrid.editable` of the grid. During `load_table()` the grid is read-only; a value set then is applied when the load ends.

### page
`int` **page** = `0`
- `void set_page(value: int)`
- `int get_page()`

The shown page, from `0`. Values after the last page show the last page. Setting it while `page_size` is `0` (all rows on one page) does nothing and is not an error, because `0` was set on purpose. Scenes do not save it.

### page_size
`int` **page_size** = `100`
- `void set_page_size(value: int)`
- `int get_page_size()`

The rows per page; `0` shows all rows, which freezes the editor on large tables, so set it only on purpose. Forwarded to `DataTableGrid.row_limit` of the grid. A scene saves it like any property.

### search_visible
`bool` **search_visible** = `true`
- `void set_search_visible(value: bool)`
- `bool is_search_visible()`

If `true`, the search field is shown. It is the last child of the toolbar: it ends the last toolbar line when it fits there and wraps to a line of its own otherwise, and it is hidden with the toolbar (`toolbar_visible`). It filters the grid with `DataTableGrid.filter_text` (all columns).

### status_bar_visible
`bool` **status_bar_visible** = `true`
- `void set_status_bar_visible(value: bool)`
- `bool is_status_bar_visible()`

If `true`, the status bar is shown.

### table
`DataTable` **table**
- `void set_table(value: DataTable)`
- `DataTable get_table()`

The [DataTable](Class-DataTable) the grid shows (forwarded to `DataTableGrid.table`).

### toolbar_buttons
`ToolbarButton` **toolbar_buttons** = `3`
- `void set_toolbar_buttons(value: ToolbarButton)`
- `ToolbarButton get_toolbar_buttons()`

The built-in toolbar buttons that are shown. The default is `TOOLBAR_ADD_ROW` and `TOOLBAR_REMOVE_ROWS`. Add and remove emit `DataTableGrid.row_add_requested` and `DataTableGrid.rows_removal_requested` of the grid, the same signals as the `Insert` and `Delete` keys.

### toolbar_visible
`bool` **toolbar_visible** = `true`
- `void set_toolbar_visible(value: bool)`
- `bool is_toolbar_visible()`

If `true`, the toolbar is shown.

### undo_redo
`UndoRedo` **undo_redo**
- `void set_undo_redo(value: UndoRedo)`
- `UndoRedo get_undo_redo()`

The history that records the edits, or `null` for none (the default). While it is set, the container applies all edits of the grid (`DataTableGrid.commit_edits` is turned off) and records them as undo steps; setting `null` gives `DataTableGrid.commit_edits` back. The container does not own the history: set `null` first, then free it yourself (if it is freed first, the container gives `DataTableGrid.commit_edits` back on the next edit). Setting a new `table` clears the history. Undoing a column removal or a column retype restores the cells, and a removed column gets its [DataLayoutColumn](Class-DataLayoutColumn) back. Do not set `DataTableGrid.commit_edits` to `true` yourself while the history is set; edits would be applied twice.

## Method Descriptions

### _get_status_text
`String` **_get_status_text**() virtual const

Override to change the text on the left of the status bar. The default is `"12 / 340 rows, 2 selected"`: the rows the grid shows (see `DataTableGrid.get_shown_row_count()`), the rows of the table and the selected rows, with the thousands separated for the locale (`100,000`). If more rows are selected than the shown page holds, it adds the count on the page: `"100,000 / 100,000 rows, 100,000 selected (1,000 on this page)"`. It is rebuilt when the selection, the filter or the rows of the table change.

### cancel_load
`void` **cancel_load**()

Stops the running `load_table()`. The rows read so far stay in `table`, and `load_finished` is emitted with `ERR_SKIP`, or `ERR_CANCELED` if `application/run/specific_errors` is on. Does nothing if no load is running.

### get_grid
`DataTableGrid` **get_grid**() const

Returns the grid. Connect to its signals and set its properties (`DataTableGrid.select_mode`, `DataTableGrid.column_edit`, ...) as for a grid on its own. Do not set its `DataTableGrid.table`; use `table` so the status stays in sync.

### get_load_progress
`float` **get_load_progress**() const

Returns the progress of the running `load_table()` from `0.0` to `1.0`, by bytes read or by rows, as the file allows. Returns `1.0` after the load has finished.

### get_page_count
`int` **get_page_count**() const

Returns the number of pages of the rows the grid shows (at least `1`; `1` if `page_size` is `0`).

### get_status_bar
`HBoxContainer` **get_status_bar**() const

Returns the status bar. It holds the status text, the row field of `Ctrl + G`, the message (`set_status_message()`) and the paging bar; children you add come after them.

### get_toolbar
`HFlowContainer` **get_toolbar**() const

Returns the toolbar. It holds the four built-in buttons (shown as set in `toolbar_buttons`); children you add come before the search field, which stays last. It is a [HFlowContainer](https://docs.godotengine.org/en/stable/classes/class_hflowcontainer.html): when the table is narrow, the buttons wrap to a second line.

### get_view
`DataTableView` **get_view**() const

Returns the [DataTableView](Class-DataTableView) of a table that `load_table()` opened above the memory budget, or `null`. See `is_paged()`.

### is_loading
`bool` **is_loading**() const

Returns `true` while a `load_table()` runs. The table is read-only until `load_finished` is emitted.

### is_paged
`bool` **is_paged**() const

Returns `true` if `load_table()` opened the file as a [DataTableView](Class-DataTableView): its estimated size as a [DataTable](Class-DataTable) is above `filesystem/data_tables/memory_budget_mb`. The grid then shows one page of the file (`page_size` rows, `1000` by default; the paging bar and `page` go to the view, and its **All** item is disabled), sorting by a column title and the search field scan the whole file in the background (the search waits 0.3 s after the last key), and the status bar shows the progress. Cell edits, pasted cells, added and removed rows go to the view and are written with `DataTableView.save()`. The columns are the columns of the file: renaming, retyping, inserting and removing columns is off.

### load_table
`Error` **load_table**(path: `String`, layout: `DataLayout` = `null`)

Loads the file at `path` in the background into a new `table`: a worker thread opens it with a [DataTableReader](Class-DataTableReader) (the status shows "Reading" and the progress stays `0` until then) and reads chunks of 4096 rows; the first rows show after the first chunk. Returns `ERR_FILE_NOT_FOUND` or `ERR_FILE_UNRECOGNIZED` at once, before a running load is touched; every other result, also an error of opening the file, comes with `load_finished`. A running load is cancelled first (`load_finished` is emitted as after `cancel_load()`); setting `table` cancels it too. While loading, the grid is not editable or sortable, search is read-only, and `Esc` calls `cancel_load()`. Web builds without threads load 4 ms per frame on the main thread.

### set_empty_text
`void` **set_empty_text**(text: `String`)

Sets the text shown over the grid while the table has no rows. An empty `text` restores the default ("No rows", or "No table" without a `table`).

### set_redo_enabled
`void` **set_redo_enabled**(enabled: `bool`)

Enables or disables the redo button. For owners with their own history (no `undo_redo`); with an `undo_redo` the button follows its history.

### set_status_message
`void` **set_status_message**(text: `String`)

Sets the message on the right of the status bar, for example `"Saved"`. An empty `text` clears it.

### set_undo_enabled
`void` **set_undo_enabled**(enabled: `bool`)

Enables or disables the undo button. For owners with their own history (no `undo_redo`); with an `undo_redo` the button follows its history.

### update_status
`void` **update_status**()

Rebuilds the status text now (calls `_get_status_text()` again). Call it when a custom status text depends on something the container does not watch, such as cell edits.

## Example

**GDScript**
```gdscript
var table = DataTable.new()
table.add_column(&"name", TYPE_STRING)
table.add_column(&"hp", TYPE_INT)
table.add_row({ "name": "Archer", "hp": 40 })

var history = UndoRedo.new() # The box does not own it.
var box = DataTableContainer.new()
box.table = table
box.undo_redo = history
box.toolbar_buttons = DataTableContainer.TOOLBAR_ADD_ROW | DataTableContainer.TOOLBAR_REMOVE_ROWS | DataTableContainer.TOOLBAR_UNDO | DataTableContainer.TOOLBAR_REDO
box.get_toolbar().add_child(Button.new())
add_child(box)

# Later, when the box is no longer used:
box.undo_redo = null
history.free()
```

**C#**
```csharp
var table = new DataTable();
table.AddColumn("name", Variant.Type.String);
table.AddColumn("hp", Variant.Type.Int);
table.AddRow(new Godot.Collections.Dictionary { { "name", "Archer" }, { "hp", 40 } });

var history = new UndoRedo(); // The box does not own it.
var box = new DataTableContainer();
box.Table = table;
box.UndoRedo = history;
box.ToolbarButtons = DataTableContainer.ToolbarButton.AddRow | DataTableContainer.ToolbarButton.RemoveRows | DataTableContainer.ToolbarButton.Undo | DataTableContainer.ToolbarButton.Redo;
box.GetToolbar().AddChild(new Button());
AddChild(box);

// Later, when the box is no longer used:
box.UndoRedo = null;
history.Dispose();
```

## Guides

- [Data tables](Data-Tables)
- [Subtitles dock](Subtitles-Dock)
