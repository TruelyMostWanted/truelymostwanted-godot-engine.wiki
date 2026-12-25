# DataTableGrid

> [!IMPORTANT]
> **CREATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **LAST UPDATED IN:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#479](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/479) [!503](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/pull/503)

**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A control that shows and edits the cells of a [DataTable](https://docs.godotengine.org/en/stable/classes/class_datatable.html).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Methods](#methods)<br>
4\. [Signals](#signals)<br>
&emsp;4.1\. [cell_activated(row: `int`, column: `int`)](#cell_activatedrow-int-column-int)<br>
&emsp;4.2\. [cell_clicked(row: `int`, column: `int`, at_position: `Vector2`, mouse_button_index: `int`)](#cell_clickedrow-int-column-int-at_position-vector2-mouse_button_index-int)<br>
&emsp;4.3\. [cell_edited(row: `int`, column: `int`, value: `Variant`)](#cell_editedrow-int-column-int-value-variant)<br>
&emsp;4.4\. [cells_pasted(rows: `PackedInt32Array`, columns: `PackedInt32Array`, values: `Array`)](#cells_pastedrows-packedint32array-columns-packedint32array-values-array)<br>
&emsp;4.5\. [column_edit_requested(column: `int`, action: `int`, value: `Variant`)](#column_edit_requestedcolumn-int-action-int-value-variant)<br>
&emsp;4.6\. [column_title_clicked(column: `int`, at_position: `Vector2`, mouse_button_index: `int`)](#column_title_clickedcolumn-int-at_position-vector2-mouse_button_index-int)<br>
&emsp;4.7\. [empty_clicked(at_position: `Vector2`, mouse_button_index: `int`)](#empty_clickedat_position-vector2-mouse_button_index-int)<br>
&emsp;4.8\. [filter_changed()](#filter_changed)<br>
&emsp;4.9\. [row_add_requested(row: `int`)](#row_add_requestedrow-int)<br>
&emsp;4.10\. [row_drop_requested(row: `int`, column: `int`, value: `Variant`)](#row_drop_requestedrow-int-column-int-value-variant)<br>
&emsp;4.11\. [row_range_changed()](#row_range_changed)<br>
&emsp;4.12\. [rows_removal_requested(rows: `PackedInt32Array`)](#rows_removal_requestedrows-packedint32array)<br>
&emsp;4.13\. [selection_changed()](#selection_changed)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum SelectionKind](#enum-selectionkind)<br>
&emsp;5.2\. [enum ColumnAction](#enum-columnaction)<br>
&emsp;5.3\. [enum RowHeaderMode](#enum-rowheadermode)<br>
&emsp;5.4\. [enum ColumnPermission (bitfield)](#enum-columnpermission-bitfield)<br>
6\. [What Applies When](#what-applies-when)<br>
7\. [Constants](#constants)<br>
8\. [Theme Properties](#theme-properties)<br>
9\. [Property Descriptions](#property-descriptions)<br>
&emsp;9.1\. [clip_contents](#clip_contents)<br>
&emsp;9.2\. [column_edit](#column_edit)<br>
&emsp;9.3\. [column_titles_visible](#column_titles_visible)<br>
&emsp;9.4\. [column_types_visible](#column_types_visible)<br>
&emsp;9.5\. [commit_edits](#commit_edits)<br>
&emsp;9.6\. [editable](#editable)<br>
&emsp;9.7\. [filter_case_sensitive](#filter_case_sensitive)<br>
&emsp;9.8\. [filter_column](#filter_column)<br>
&emsp;9.9\. [filter_text](#filter_text)<br>
&emsp;9.10\. [focus_mode](#focus_mode)<br>
&emsp;9.11\. [row_limit](#row_limit)<br>
&emsp;9.12\. [row_header](#row_header)<br>
&emsp;9.13\. [row_number_offset](#row_number_offset)<br>
&emsp;9.14\. [row_offset](#row_offset)<br>
&emsp;9.15\. [select_mode](#select_mode)<br>
&emsp;9.16\. [sort_column](#sort_column)<br>
&emsp;9.17\. [sort_order](#sort_order)<br>
&emsp;9.18\. [sortable](#sortable)<br>
&emsp;9.19\. [table](#table)<br>
10\. [Method Descriptions](#method-descriptions)<br>
&emsp;10.1\. [_create_cell_editor](#_create_cell_editor)<br>
&emsp;10.2\. [_filter_row](#_filter_row)<br>
&emsp;10.3\. [_get_cell_background_color](#_get_cell_background_color)<br>
&emsp;10.4\. [_get_cell_font_color](#_get_cell_font_color)<br>
&emsp;10.5\. [_get_cell_text](#_get_cell_text)<br>
&emsp;10.6\. [_get_cell_tooltip](#_get_cell_tooltip)<br>
&emsp;10.7\. [_get_column_types](#_get_column_types)<br>
&emsp;10.8\. [_get_drop_value](#_get_drop_value)<br>
&emsp;10.9\. [_parse_cell_text](#_parse_cell_text)<br>
&emsp;10.10\. [apply_column_edit](#apply_column_edit)<br>
&emsp;10.11\. [begin_rename_column](#begin_rename_column)<br>
&emsp;10.12\. [cancel_cell_edit](#cancel_cell_edit)<br>
&emsp;10.13\. [deselect_all](#deselect_all)<br>
&emsp;10.14\. [edit_cell](#edit_cell)<br>
&emsp;10.15\. [ensure_cell_visible](#ensure_cell_visible)<br>
&emsp;10.16\. [get_cell_edit_value](#get_cell_edit_value)<br>
&emsp;10.17\. [get_cell_rect](#get_cell_rect)<br>
&emsp;10.18\. [get_column_menu](#get_column_menu)<br>
&emsp;10.19\. [get_column_menu_column](#get_column_menu_column)<br>
&emsp;10.20\. [get_column_width](#get_column_width)<br>
&emsp;10.21\. [get_selected_cell](#get_selected_cell)<br>
&emsp;10.22\. [get_selected_row_count](#get_selected_row_count)<br>
&emsp;10.23\. [get_selected_rows](#get_selected_rows)<br>
&emsp;10.24\. [get_shown_row_count](#get_shown_row_count)<br>
&emsp;10.25\. [get_table_row](#get_table_row)<br>
&emsp;10.26\. [get_view_row](#get_view_row)<br>
&emsp;10.27\. [is_column_editable](#is_column_editable)<br>
&emsp;10.28\. [is_column_expand](#is_column_expand)<br>
&emsp;10.29\. [is_editing](#is_editing)<br>
&emsp;10.30\. [is_row_selected](#is_row_selected)<br>
&emsp;10.31\. [select_cell](#select_cell)<br>
&emsp;10.32\. [select_row](#select_row)<br>
&emsp;10.33\. [set_cell_edit_value](#set_cell_edit_value)<br>
&emsp;10.34\. [set_column_editable](#set_column_editable)<br>
&emsp;10.35\. [set_column_expand](#set_column_expand)<br>
&emsp;10.36\. [set_column_width](#set_column_width)<br>
&emsp;10.37\. [set_filter](#set_filter)<br>
&emsp;10.38\. [submit_cell_edit](#submit_cell_edit)<br>
11\. [Example](#example)<br>
12\. [Guides](#guides)
<!-- /toc -->

## Description

`DataTableGrid` draws the cells of its [table](#table): column titles with the column type and the sort arrow, row numbers, and one line per row.

- **Fast:** it draws only the visible rows (all rows have the same height), so a table with 100,000 rows scrolls as fast as one with 100. No item per cell: it reads the cells while drawing and redraws only when the table emits one of its signals.
- **A view:** sorting ([sortable](#sortable)), the filter ([filter_text](#filter_text)) and paging ([row_limit](#row_limit)) change only what is shown. Row indices in the methods and signals are always table rows.
- **Selection, keys, copy and paste:** [select_mode](#select_mode).
- **Editing:** cells with [editable](#editable), titles with [column_edit](#column_edit). Which editor opens: [What Applies When](#what-applies-when).
- **Row header:** [row_header](#row_header).

## Properties

| Version | Type | Name | Default |
|---|---|---|---|
| 0.3.0 | `bool` | [clip_contents](#clip_contents) | `true` |
| 0.3.0 | `ColumnPermission` | [column_edit](#column_edit) | `8` |
| 0.3.0 | `bool` | [column_titles_visible](#column_titles_visible) | `true` |
| 0.3.0 | `bool` | [column_types_visible](#column_types_visible) | `true` |
| 0.3.0 | `bool` | [commit_edits](#commit_edits) | `true` |
| 0.3.0 | `bool` | [editable](#editable) | `true` |
| 0.3.0 | `bool` | [filter_case_sensitive](#filter_case_sensitive) | `false` |
| 0.3.0 | `int` | [filter_column](#filter_column) | `-1` |
| 0.3.0 | `String` | [filter_text](#filter_text) | `""` |
| 0.3.0 | `Control.FocusMode` | [focus_mode](#focus_mode) | `2` |
| 0.3.0 | `int` | [row_limit](#row_limit) | `0` |
| 0.3.0 | `RowHeaderMode` | [row_header](#row_header) | `0` |
| 0.3.0 | `int` | [row_number_offset](#row_number_offset) | `0` |
| 0.3.0 | `int` | [row_offset](#row_offset) | `0` |
| 0.3.0 | `SelectionKind` | [select_mode](#select_mode) | `1` |
| 0.3.0 | `int` | [sort_column](#sort_column) | `-1` |
| 0.3.0 | `DataTable.SortOrder` | [sort_order](#sort_order) | `0` |
| 0.3.0 | `bool` | [sortable](#sortable) | `true` |
| 0.3.0 | `DataTable` | [table](#table) |  |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.3.0 | `Control` | [_create_cell_editor](#_create_cell_editor)(row: `int`, column: `int`) virtual |
| 0.3.0 | `bool` | [_filter_row](#_filter_row)(row: `int`, text: `String`, column: `int`) virtual const |
| 0.3.0 | `Color` | [_get_cell_background_color](#_get_cell_background_color)(row: `int`, column: `int`) virtual const |
| 0.3.0 | `Color` | [_get_cell_font_color](#_get_cell_font_color)(row: `int`, column: `int`) virtual const |
| 0.3.0 | `String` | [_get_cell_text](#_get_cell_text)(row: `int`, column: `int`) virtual const |
| 0.3.0 | `String` | [_get_cell_tooltip](#_get_cell_tooltip)(row: `int`, column: `int`) virtual const |
| 0.3.0 | `PackedInt32Array` | [_get_column_types](#_get_column_types)(column: `int`) virtual const |
| 0.3.0 | `Variant` | [_get_drop_value](#_get_drop_value)(row: `int`, column: `int`, data: `Variant`) virtual const |
| 0.3.0 | `Variant` | [_parse_cell_text](#_parse_cell_text)(row: `int`, column: `int`, text: `String`) virtual const |
| 0.3.0 | `bool` | [apply_column_edit](#apply_column_edit)(column: `int`, action: `ColumnAction`, value: `Variant` = `null`) |
| 0.3.0 | `bool` | [begin_rename_column](#begin_rename_column)(column: `int`) |
| 0.3.0 | `void` | [cancel_cell_edit](#cancel_cell_edit)() |
| 0.3.0 | `void` | [deselect_all](#deselect_all)() |
| 0.3.0 | `bool` | [edit_cell](#edit_cell)(row: `int`, column: `int`) |
| 0.3.0 | `void` | [ensure_cell_visible](#ensure_cell_visible)(row: `int`, column: `int`) |
| 0.3.0 | `Variant` | [get_cell_edit_value](#get_cell_edit_value)() const |
| 0.3.0 | `Rect2` | [get_cell_rect](#get_cell_rect)(row: `int`, column: `int`) const |
| 0.3.0 | `PopupMenu` | [get_column_menu](#get_column_menu)() |
| 0.3.0 | `int` | [get_column_menu_column](#get_column_menu_column)() const |
| 0.3.0 | `int` | [get_column_width](#get_column_width)(column: `int`) const |
| 0.3.0 | `Vector2i` | [get_selected_cell](#get_selected_cell)() const |
| 0.3.0 | `int` | [get_selected_row_count](#get_selected_row_count)() const |
| 0.3.0 | `PackedInt32Array` | [get_selected_rows](#get_selected_rows)() const |
| 0.3.0 | `int` | [get_shown_row_count](#get_shown_row_count)() const |
| 0.3.0 | `int` | [get_table_row](#get_table_row)(view_row: `int`) const |
| 0.3.0 | `int` | [get_view_row](#get_view_row)(row: `int`) const |
| 0.3.0 | `bool` | [is_column_editable](#is_column_editable)(column: `int`) const |
| 0.3.0 | `bool` | [is_column_expand](#is_column_expand)(column: `int`) const |
| 0.3.0 | `bool` | [is_editing](#is_editing)() const |
| 0.3.0 | `bool` | [is_row_selected](#is_row_selected)(row: `int`) const |
| 0.3.0 | `void` | [select_cell](#select_cell)(row: `int`, column: `int`) |
| 0.3.0 | `void` | [select_row](#select_row)(row: `int`, single: `bool` = `true`) |
| 0.3.0 | `void` | [set_cell_edit_value](#set_cell_edit_value)(value: `Variant`) |
| 0.3.0 | `void` | [set_column_editable](#set_column_editable)(column: `int`, editable: `bool`) |
| 0.3.0 | `void` | [set_column_expand](#set_column_expand)(column: `int`, expand: `bool`) |
| 0.3.0 | `void` | [set_column_width](#set_column_width)(column: `int`, width: `int`) |
| 0.3.0 | `void` | [set_filter](#set_filter)(text: `String`, column: `int` = `-1`) |
| 0.3.0 | `void` | [submit_cell_edit](#submit_cell_edit)(value: `Variant`) |

## Signals

### cell_activated(row: `int`, column: `int`)

Emitted when a cell that cannot be edited is double-clicked or `Enter` is pressed on it.

### cell_clicked(row: `int`, column: `int`, at_position: `Vector2`, mouse_button_index: `int`)

Emitted when a cell is clicked with any mouse button, after the selection changed. Use it to show a context menu for the selected rows.

### cell_edited(row: `int`, column: `int`, value: `Variant`)

Emitted when the user changed a cell by editing or toggling. `value` has the column type. With `commit_edits`, the table already holds the value. A paste emits `cells_pasted` instead.

### cells_pasted(rows: `PackedInt32Array`, columns: `PackedInt32Array`, values: `Array`)

Emitted once per paste (`Ctrl + V`) with every changed cell: the table row, the column and the new value (of the column type) at the same index. Cells that are read-only, unchanged or do not convert are left out. With `commit_edits`, the table already holds the values; without it, the caller applies them, for example as one undo step.

### column_edit_requested(column: `int`, action: `int`, value: `Variant`)

Emitted when a header edit was asked for, by the user in the title or the column menu or by `apply_column_edit()`, after the grid changed the table if `commit_edits` is on. `action` is a `ColumnAction`; `value` is the new name, the new `Variant.Type`, or for an insert a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with the `"name"` and `"type"` of the new column (`column` is its position). Without `commit_edits` the caller applies the edit, for example as an undo action.

### column_title_clicked(column: `int`, at_position: `Vector2`, mouse_button_index: `int`)

Emitted when a column title is clicked, after sorting (see `sortable`).

### empty_clicked(at_position: `Vector2`, mouse_button_index: `int`)

Emitted when the area below the last row is clicked, for example to show a menu that adds rows.

### filter_changed()

Emitted when `filter_text`, `filter_column` or `filter_case_sensitive` changed, and when the shown rows changed while a filter is set (rows added or removed, the table reloaded).

### row_add_requested(row: `int`)

Emitted when `Insert` is pressed in an `editable` grid. `row` is the table row after the selected cell, or the row count if no cell is selected. The grid does not add the row itself.

### row_drop_requested(row: `int`, column: `int`, value: `Variant`)

Emitted when data is dropped on an `editable` grid below the rows, on a row number or on an empty table (not on a cell, which takes the data or refuses it) and this signal has a connection. `column` is the first editable column that takes the data and `value` what `_get_drop_value()` returned for it. `row` is the row count: the new row goes to the end. The grid does not add the row itself. Without a connection such a drop is refused.

### row_range_changed()

Emitted when `row_offset` or `row_limit` changed.

### rows_removal_requested(rows: `PackedInt32Array`)

Emitted when `Delete` is pressed in an `editable` grid with selected rows (after the user confirmed, if some of the rows are not on the shown page). `rows` are the selected table rows in ascending order. The grid does not remove the rows itself.

### selection_changed()

Emitted when the selected rows or cells, or the selected cell, changed.

## Enumerations

### enum SelectionKind

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `SELECTION_KIND_ROW` | 0 | One row is selected at a time. |
| 0.3.0 | `SELECTION_KIND_ROWS` | 1 | Several rows can be selected: `Ctrl` + click toggles a row, `Shift` + click or `Shift` + arrow selects a range. |
| 0.3.0 | `SELECTION_KIND_CELLS` | 2 | A rectangle of cells is selected, from the cell where the selection started to the selected cell, as in a spreadsheet. |
| 0.3.0 | `SELECTION_KIND_NONE` | 3 | Nothing can be selected: clicks and keys select nothing and the keys only scroll. Clicks are still reported by `cell_clicked`, so a read-only list such as a leaderboard works. |

### enum ColumnAction

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `COLUMN_ACTION_RENAME` | 0 | Gives the column another name. |
| 0.3.0 | `COLUMN_ACTION_RETYPE` | 1 | Changes the type of the column; the cells are converted. |
| 0.3.0 | `COLUMN_ACTION_INSERT` | 2 | Inserts a new column. |
| 0.3.0 | `COLUMN_ACTION_REMOVE` | 3 | Removes the column. |
| 0.3.0 | `COLUMN_ACTION_ROW_HEADER` | 4 | `true` uses the column `column` as the row header (the key column; a String or int column), `false` clears the key column. The entry "Use as Row Header" of the column menu does this. |

### enum RowHeaderMode
| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `ROW_HEADER_AUTO` | 0 | The keys of the key column if `table` has one (see `DataTable.key_column`), else the row numbers. |
| 0.3.0 | `ROW_HEADER_NUMBERS` | 1 | The row numbers (from 1), left of the rows. |
| 0.3.0 | `ROW_HEADER_KEY` | 2 | The keys of the key column, in the pinned gutter in title style. Without a key column, the row numbers. |
| 0.3.0 | `ROW_HEADER_NONE` | 3 | No row header. |

### enum ColumnPermission (bitfield)

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `COLUMN_PERMISSION_NONE` | 0 | No header edits. |
| 0.3.0 | `COLUMN_PERMISSION_RENAME` | 1 | The user can rename a column: double click on its title or `Shift + F2` edits the name in place. |
| 0.3.0 | `COLUMN_PERMISSION_RETYPE` | 2 | The user can change the type of a column: the type in the title opens a menu of the types of `_get_column_types()`. A change that loses cells asks first. |
| 0.3.0 | `COLUMN_PERMISSION_STRUCTURE` | 4 | The user can insert and remove columns with the column menu. |
| 0.3.0 | `COLUMN_PERMISSION_RESIZE` | 8 | The user can drag the right edge of a title to change the width of the column. |

## What Applies When

The editor a cell opens when [editable](#editable) is `true`, and what a touchscreen and a screen reader get.

| When | What applies or shows |
|---|---|
| `int` column, or `float` column with a range hint | A [SpinBox](https://docs.godotengine.org/en/stable/classes/class_spinbox.html). |
| Column with an enum hint | An [OptionButton](https://docs.godotengine.org/en/stable/classes/class_optionbutton.html). |
| [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) column | A [ColorPickerButton](https://docs.godotengine.org/en/stable/classes/class_colorpickerbutton.html). |
| [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) column, and [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) cells of columns without a type, such as plural forms | A [TextEdit](https://docs.godotengine.org/en/stable/classes/class_textedit.html) with one line per item. |
| `bool` cells | Check boxes that toggle with a click or `Space`. |
| Every other type | A [LineEdit](https://docs.godotengine.org/en/stable/classes/class_lineedit.html). |
| On a touchscreen | A finger that moves more than `ProjectSettings.gui/common/default_scroll_deadzone` (at least 8 pixels) scrolls the grid and lets it coast. A tap selects the cell and a double tap edits it. |
| A screen reader | It sees a table with column headers and the rows and cells in view. |

## Constants

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.3.0 | `SORT_COLUMN_NONE` | -1 | The value of `sort_column` for a view in table order. |
| 0.3.0 | `FILTER_ALL_COLUMNS` | -1 | The value of `filter_column` for every column. |

## Theme Properties

| Version | Type | Name | Default | Description |
|---|---|---|---|---|
| 0.3.0 | `Color` | `font_color` | `Color(0.7, 0.7, 0.7, 1)` | Text color of the cells. |
| 0.3.0 | `Color` | `font_disabled_color` | `Color(0.875, 0.875, 0.875, 0.5)` | Color of the row numbers, the type names in the titles and the dash of absent cells. |
| 0.3.0 | `Color` | `font_selected_color` | `Color(1, 1, 1, 1)` | Text color of selected cells. |
| 0.3.0 | `Color` | `guide_color` | `Color(0.7, 0.7, 0.7, 0.25)` | Color of the lines between rows and columns. |
| 0.3.0 | `Color` | `row_header_duplicate_color` | `Color(1, 0.45, 0.4, 1)` | Text color of a key in the row header that an earlier row uses already. |
| 0.3.0 | `Color` | `title_button_color` | `Color(0.875, 0.875, 0.875, 1)` | Text color of the column titles. |
| 0.3.0 | `int` | `h_separation` | `4` | Horizontal space between the text and the edges of a cell. |
| 0.3.0 | `int` | `row_header_max_width` | `200` | The largest width of the row header with keys (`ROW_HEADER_KEY`); longer keys are cut. |
| 0.3.0 | `int` | `v_separation` | `4` | Vertical space added to the text height of a row. |
| 0.3.0 | `Font` | `font` |  | Font of the cells and row numbers. |
| 0.3.0 | `Font` | `title_button_font` |  | Font of the column titles. |
| 0.3.0 | `int` | `font_size` |  | Font size of the cells and row numbers. |
| 0.3.0 | `int` | `title_button_font_size` |  | Font size of the column titles. |
| 0.3.0 | `Texture2D` | `checked` |  | Icon of a [bool] cell that is `true`. |
| 0.3.0 | `Texture2D` | `sort_ascending` |  | Arrow in the title of the `sort_column` when sorted ascending. |
| 0.3.0 | `Texture2D` | `sort_descending` |  | Arrow in the title of the `sort_column` when sorted descending. |
| 0.3.0 | `Texture2D` | `unchecked` |  | Icon of a [bool] cell that is `false`. |
| 0.3.0 | `StyleBox` | `cursor` |  | Frame of the selected cell while the grid has the focus. |
| 0.3.0 | `StyleBox` | `cursor_unfocused` |  | Frame of the selected cell while the grid does not have the focus. |
| 0.3.0 | `StyleBox` | `focus` |  | Drawn over the grid while it has the focus. |
| 0.3.0 | `StyleBox` | `hovered` |  | Background of the row under the mouse. |
| 0.3.0 | `StyleBox` | `panel` |  | Background of the grid. |
| 0.3.0 | `StyleBox` | `selected` |  | Background of selected rows and cells while the grid does not have the focus. |
| 0.3.0 | `StyleBox` | `selected_focus` |  | Background of selected rows and cells while the grid has the focus. |
| 0.3.0 | `StyleBox` | `title_button_normal` |  | Background of the column titles and the row numbers. |
| 0.3.0 | `StyleBox` | `title_type_chip` |  | The background of the type in a title when `COLUMN_PERMISSION_RETYPE` is on. |

## Property Descriptions

### clip_contents
`bool` **clip_contents** = `true`
- `void set_clip_contents(value: bool)`
- `bool is_clipping_contents()`

### column_edit
`ColumnPermission` **column_edit** = `8`
- `void set_column_edit(value: ColumnPermission)`
- `ColumnPermission get_column_edit()`

The header edits the grid offers, a combination of `ColumnPermission` flags. Rename, type and structure edits also need `editable` and an editable column (see `set_column_editable()`).

- **Rename:** the user can rename a column in place (double click on the title or `Shift + F2`).
- **Type:** a click on the type in the title opens a menu. A change that loses cells asks first.
- **Column menu:** right-click, `Menu` or `Shift + F10` (see `get_column_menu()`) to sort, insert and remove columns.
- **Each edit** emits `column_edit_requested`. With `commit_edits` the grid also changes the table.

### column_titles_visible
`bool` **column_titles_visible** = `true`
- `void set_column_titles_visible(value: bool)`
- `bool is_column_titles_visible()`

If `true`, the column titles are shown above the rows.

### column_types_visible
`bool` **column_types_visible** = `true`
- `void set_column_types_visible(value: bool)`
- `bool is_column_types_visible()`

If `true`, the column titles show the type of the column.

### commit_edits
`bool` **commit_edits** = `true`
- `void set_commit_edits(value: bool)`
- `bool is_commit_edits()`

If `true`, edited and pasted values are written to the table. If `false`, the grid only emits `cell_edited` and the caller writes the value, for example through an undo history.

### editable
`bool` **editable** = `true`
- `void set_editable(value: bool)`
- `bool is_editable()`

If `true`, cells can be edited and pasted, and `Delete` and `Insert` emit `rows_removal_requested` and `row_add_requested`.

- **Open an editor:** `Enter`, `F2` or a double click opens an editor over the cell. Which editor: [What Applies When](#what-applies-when).
- **Apply or cancel:** `Enter` or `Tab` applies the value, `Escape` cancels.
- **Your own:** override `_create_cell_editor()` for other editors, `_get_cell_background_color()`, `_get_cell_font_color()` and `_get_cell_tooltip()` to mark single cells, and `_get_cell_text()` with `_parse_cell_text()` for another text format of the values.
- **Rows:** `Delete` emits `rows_removal_requested` and `Insert` emits `row_add_requested`. The grid does not remove or add rows itself.
- **Drops:** data dropped on an editable cell is written to it as an edit (see `cell_edited`). `_get_drop_value()` decides what is written.

### filter_case_sensitive
`bool` **filter_case_sensitive** = `false`
- `void set_filter_case_sensitive(value: bool)`
- `bool is_filter_case_sensitive()`

If `true`, the default of `_filter_row()` matches the case of the text.

### filter_column
`int` **filter_column** = `-1`
- `void set_filter_column(value: int)`
- `int get_filter_column()`

The column the filter looks at, or `FILTER_ALL_COLUMNS` for every column.

### filter_text
`String` **filter_text** = `""`
- `void set_filter_text(value: String)`
- `String get_filter_text()`

Shows only the rows that match this text (see `_filter_row()`); an empty text shows every row. The filter hides rows in the view only: selection, sorting, copy, paste and the keys use the shown rows, and the table and the table rows in the signals stay the same. Rows added later stay shown until the filter changes. When no row matches, the grid says so.

### focus_mode
`Control.FocusMode` **focus_mode** = `2`
- `void set_focus_mode(value: Control.FocusMode)`
- `Control.FocusMode get_focus_mode()`

### row_limit
`int` **row_limit** = `0`
- `void set_row_limit(value: int)`
- `int get_row_limit()`

The number of view rows shown from `row_offset` on. `0` shows all rows from the offset.

**Paging.** `row_offset` and `row_limit` cut the view to a page: the view rows from `row_offset` up to, not including, `row_offset + row_limit` of the sorted and filtered order.

- **The whole table:** sorting and filtering always cover the whole table, and a page change copies no rows.
- **Selection:** it stays in table rows across pages.
- **`Ctrl + A`** selects every row of the table, not only the shown page (as a spreadsheet does), and `Ctrl + C` copies all of them.
- **`Delete`** with selected rows on other pages asks first ("Remove 100,000 rows? 99,000 of them are on other pages.").
- **Rows that go:** the page stays inside the shown rows when rows are removed or the filter hides rows.
- **Keys:** `Ctrl + Page Down` and `Ctrl + Page Up` step one page (`row_limit` rows) and stop at the first and the last page. The arrow keys, `Page Up`, `Page Down`, `Home` and `End` stay on the shown page.
- **`ensure_cell_visible()`** shows the page of a row.

### row_header
`RowHeaderMode` **row_header** = `0`
- `void set_row_header(value: RowHeaderMode)`
- `RowHeaderMode get_row_header()`

The header left of the rows (see `RowHeaderMode`). With `ROW_HEADER_KEY` or `ROW_HEADER_AUTO` on a table with a key column, the keys stay in the pinned gutter while the columns scroll to the right. The corner cell shows the name of the key column: a click sorts by it, a double click renames it. A click on a row header selects the row, `Ctrl` + click adds it to the selection, and a double click edits the key. A duplicate key (one that an earlier row has too) is drawn in the warning color with a tooltip and kept. The cursor never lands on the key column, it is not drawn among the columns.

The width of the header is the widest key of the visible page, at most the theme constant `row_header_max_width` (default `200`; longer keys end with an ellipsis and show the full key as tooltip). The width is measured when the page changes.

**Note:** Replaces `row_numbers_visible` (removed). `row_numbers_visible = true` is `ROW_HEADER_NUMBERS`, and `false` is `ROW_HEADER_NONE`.

**Editor:** the "Data Table" dock "New Matrix Table..." asks for the key column name and type, the value type, and the row keys and column keys as comma-separated lists (the counts are only used when a list is empty). "Create and Save..." then asks for the file.

### row_number_offset
`int` **row_number_offset** = `0`

The number added to the row numbers in the row header. A [DataTableContainer](Class-DataTableContainer) that pages a file with a [DataTableView](Class-DataTableView) sets it to the first row of the page, so the rows show as `3073` to `4096`.

### row_offset
`int` **row_offset** = `0`
- `void set_row_offset(value: int)`
- `int get_row_offset()`

The first view row shown (a position in the sorted and filtered order, not a table row). Setting it scrolls the grid to the top and emits `row_range_changed`. An offset after the last row shows no rows. Paging: see [row_limit](#row_limit). With a `DataTableContainer`, set `DataTableContainer.page_size` and `DataTableContainer.page` instead.

### select_mode
`SelectionKind` **select_mode** = `1`
- `void set_select_mode(value: SelectionKind)`
- `SelectionKind get_select_mode()`

How rows and cells are selected.

- **Keyboard:** the arrow keys, `Page Up`, `Page Down`, `Home` and `End` move the selected cell. `Shift` extends the selection and `Ctrl + A` selects everything.
- **Copy:** `Ctrl + C` copies the selected cells as tab-separated text, the format spreadsheets use.
- **Paste:** `Ctrl + V` pastes such text from the selected cell on and reports it with one `cells_pasted`.

### sort_column
`int` **sort_column** = `-1`
- `void set_sort_column(value: int)`
- `int get_sort_column()`

The column by which the view is sorted, or `SORT_COLUMN_NONE` to show the rows in table order. Setting it sorts again; editing a cell keeps the rows in place until then. The table does not change; to sort the data, use `DataTable.sort_rows()`.

### sort_order
`DataTable.SortOrder` **sort_order** = `0`
- `void set_sort_order(value: DataTable.SortOrder)`
- `DataTable.SortOrder get_sort_order()`

The order of the sorted view. See `sort_column`.

### sortable
`bool` **sortable** = `true`
- `void set_sortable(value: bool)`
- `bool is_sortable()`

If `true`, a left click on a column title sorts the view by that column: ascending, then descending, then unsorted. `column_title_clicked` is emitted either way.

Sorting changes only the order in which the grid shows the rows; the table keeps its order. Row indices in the methods and signals are always table rows; use `get_view_row()` and `get_table_row()` to convert.

### table
`DataTable` **table**
- `void set_table(value: DataTable)`
- `DataTable get_table()`

The table whose cells are shown. The grid follows its signals: changed cells are drawn again, added and removed rows keep the selection on the same rows.

## Method Descriptions

### _create_cell_editor
`Control` **_create_cell_editor**(row: `int`, column: `int`) virtual

Returns the editor shown over the cell at `row` and `column`, or `null` for the default editor of the column type. The grid adds the editor as its child, places it over the cell, focuses it and frees it when the edit ends. While the user types, the editor reports its value with `set_cell_edit_value()`; `Enter`, `Tab` or a focus change applies the last reported value, `Escape` cancels. Before `Enter` or `Tab` is handled, the editor loses the focus, so an editor that applies typed text on focus loss can still report it. An editor can also apply at once with `submit_cell_edit()` or end the edit with `cancel_cell_edit()`. Without a reported value, the edit is canceled.

**GDScript**
```gdscript
func _create_cell_editor(row, column):
	if column != 2:
		return null
	var slider = HSlider.new()
	slider.value = table.get_cell(row, column)
	slider.value_changed.connect(set_cell_edit_value)
	return slider
```

### _filter_row
`bool` **_filter_row**(row: `int`, text: `String`, column: `int`) virtual const

Called for every table row when the filter changes. Returns `true` if the row matches `text` in `column` (`FILTER_ALL_COLUMNS`: any column). The default matches the text of the cells, case-insensitive unless `filter_case_sensitive` is set. Override it for other matching, such as a source that searches itself.

### _get_cell_background_color
`Color` **_get_cell_background_color**(row: `int`, column: `int`) virtual const

Returns a background color for the cell, drawn under its text, for example for invalid cells or unsaved edits. A color with an alpha of `0` (the default) draws no background. Called for every drawn cell, so keep it fast.

### _get_cell_font_color
`Color` **_get_cell_font_color**(row: `int`, column: `int`) virtual const

Returns the text color of the cell. A color with an alpha of `0` (the default) uses `font_color` or `font_selected_color`.

### _get_cell_text
`String` **_get_cell_text**(row: `int`, column: `int`) virtual const

Returns the text of the cell: it is drawn, matched by the filter and measured for the column width, it is the text a `LineEdit` editor starts with, and it is copied. The default is the value as text (the name of the item for an enum column). Override it to show a value in another format, such as seconds as `1:05.250`, and override `_parse_cell_text()` to read that format back. Sorting still uses the values of the table, not this text. Called for every drawn cell, so keep it fast.

### _get_cell_tooltip
`String` **_get_cell_tooltip**(row: `int`, column: `int`) virtual const

Returns the tooltip of the cell, for example a validation message. An empty text (the default) shows the cell text.

### _get_column_types
`PackedInt32Array` **_get_column_types**(column: `int`) virtual const

Returns the `Variant.Type`s the type menu of `column` offers. The default (an empty array) offers every type a column can have. Override it for sources with limits, such as files that store only text.

### _get_drop_value
`Variant` **_get_drop_value**(row: `int`, column: `int`, data: `Variant`) virtual const

Returns the value that dropping `data` on the cell writes, or `null` to refuse the drop. For a drop that adds a row (see `row_drop_requested`), `row` is the row count: a row that does not exist yet. The default accepts a resource path ([String](https://docs.godotengine.org/en/stable/classes/class_string.html) or the first element of a [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html)) that fits the column: its type must hold a string, and with a file hint (`PROPERTY_HINT_FILE`) it must match one of the filters, with a resource type hint (`PROPERTY_HINT_RESOURCE_TYPE`) the resource must be of one of the types. Override it to accept other drag data.

### _parse_cell_text
`Variant` **_parse_cell_text**(row: `int`, column: `int`, text: `String`) virtual const

Returns the value for `text` typed in a `LineEdit` editor of the cell or pasted into it, read in the format of `_get_cell_text()`, or `null` if the text is not valid in that format. With the default (`null`) the text is converted by the type of the column.

**Example:** a grid that shows a float column in milliseconds.

```gdscript
extends DataTableGrid

func _get_cell_text(row, column):
	return "%dms" % roundi(float(table.get_cell(row, column)) * 1000.0) if column == 0 else str(table.get_cell(row, column))

func _parse_cell_text(row, column, text):
	return text.trim_suffix("ms").to_float() / 1000.0 if column == 0 and text.ends_with("ms") else null
```

### apply_column_edit
`bool` **apply_column_edit**(column: `int`, action: `ColumnAction`, value: `Variant` = `null`)

Applies a header edit if `column_edit` allows it and the grid and the column are editable, and returns `true` if it did. Nothing happens, and `false` is returned, for an empty name, a name the table has already, or a type the column has already.

With `commit_edits` the grid changes the table; either way `column_edit_requested` is emitted. What `value` is depends on `action`:

- `COLUMN_ACTION_RENAME`: the new name.
- `COLUMN_ACTION_RETYPE`: the new `Variant.Type` (the cells that do not convert become absent; the header UI asks before that).
- `COLUMN_ACTION_INSERT`: `column` is the position of the new column; `value` may be a [Dictionary](https://docs.godotengine.org/en/stable/classes/class_dictionary.html) with `"name"` and `"type"` (default: a free name such as `column_1`, type `TYPE_NIL`). The signal reports the chosen name and type in a dictionary.
- `COLUMN_ACTION_REMOVE`: not used.

### begin_rename_column
`bool` **begin_rename_column**(column: `int`)

Opens the inline name editor over the title of `column`: Enter applies it (as `COLUMN_ACTION_RENAME`), Escape or a click elsewhere cancels. A double click on a title and `Shift + F2` do the same. Returns `false` if `column_edit` has no `COLUMN_PERMISSION_RENAME`, the grid or the column is not editable, or the titles are hidden.

### cancel_cell_edit
`void` **cancel_cell_edit**()

Closes the open cell editor without changing the cell. Does nothing if no cell is being edited.

### deselect_all
`void` **deselect_all**()

Deselects all rows and cells and removes the selected cell.

### edit_cell
`bool` **edit_cell**(row: `int`, column: `int`)

Selects the cell and opens its editor. In `SELECTION_KIND_ROWS`, a cell of an already selected row keeps the selection and only moves the selected cell to it. A `bool` cell toggles instead. Returns `false` if the grid or the column is not editable (see `editable` and `set_column_editable()`) or no editor could be created.

### ensure_cell_visible
`void` **ensure_cell_visible**(row: `int`, column: `int`)

Scrolls so that the cell at `row` and `column` is visible. With a `column` of `-1`, only scrolls vertically.

### get_cell_edit_value
`Variant` **get_cell_edit_value**() const

Returns the value the open cell editor reported last with `set_cell_edit_value()`, or the cell value when the edit started.

### get_cell_rect
`Rect2` **get_cell_rect**(row: `int`, column: `int`) const

Returns the rectangle of the cell in the grid's coordinates, with the current scrolling. The rectangle can be outside the visible area.

### get_column_menu
`PopupMenu` **get_column_menu**()

Returns the menu of the column titles (right-click, `Menu` or `Shift + F10`), created at the first call. Its items sort, rename, change the type, insert and remove the column and copy its name, as far as `column_edit` allows. Add your own items with ids from 100 and connect to its `PopupMenu.id_pressed`; `get_column_menu_column()` is the column of the open menu.

### get_column_menu_column
`int` **get_column_menu_column**() const

Returns the column of the title the column menu was opened on, or `-1`.

### get_column_width
`int` **get_column_width**(column: `int`) const

Returns the width of `column` in pixels: the width set with `set_column_width()`, or else a width measured from the title and the first rows. Expanding columns (see `set_column_expand()`) are wider on screen by their share of the free width.

### get_selected_cell
`Vector2i` **get_selected_cell**() const

Returns the selected cell, the one the keyboard moves and edits: `x` is the column and `y` the table row. Both are `-1` if no cell is selected.

### get_selected_row_count
`int` **get_selected_row_count**() const

Returns the number of selected rows without building the list of `get_selected_rows()`. The selection is kept as ranges of rows, so this and `Ctrl + A` take the same time for 100 and for 100,000 rows. In `SELECTION_KIND_CELLS`, it is the number of rows of the selected cells.

### get_selected_rows
`PackedInt32Array` **get_selected_rows**() const

Returns the selected table rows in ascending order. In `SELECTION_KIND_CELLS`, these are the rows of the selected cells.

### get_shown_row_count
`int` **get_shown_row_count**() const

Returns the number of rows the view shows: the table's rows without the ones the filter hides.

### get_table_row
`int` **get_table_row**(view_row: `int`) const

Returns the table row shown at position `view_row` of the grid. Without sorting, both are the same.

### get_view_row
`int` **get_view_row**(row: `int`) const

Returns the position at which the grid shows the table row `row`. Without sorting, both are the same. Returns `-1` for a row hidden by the filter (see `filter_text`).

### is_column_editable
`bool` **is_column_editable**(column: `int`) const

Returns `true` if the cells of `column` can be edited. See `set_column_editable()`.

### is_column_expand
`bool` **is_column_expand**(column: `int`) const

Returns `true` if `column` takes a share of the free width. See `set_column_expand()`.

### is_editing
`bool` **is_editing**() const

Returns `true` while a cell editor is open.

### is_row_selected
`bool` **is_row_selected**(row: `int`) const

Returns `true` if the table row `row` is selected.

### select_cell
`void` **select_cell**(row: `int`, column: `int`)

Selects the cell at `row` and `column` and scrolls to it. In `SELECTION_KIND_ROW` and `SELECTION_KIND_ROWS`, its row becomes the only selected row. Emits `selection_changed`. Does nothing while the table has no columns.

### select_row
`void` **select_row**(row: `int`, single: `bool` = `true`)

Selects the table row `row`. If `single` is `true` (or in `SELECTION_KIND_ROW`), the other rows are deselected. In `SELECTION_KIND_CELLS`, selects all cells of the row. Emits `selection_changed`.

### set_cell_edit_value
`void` **set_cell_edit_value**(value: `Variant`)

Called by the open cell editor (see `_create_cell_editor()`) with its current value. The grid applies it on `Enter`, `Tab` or when the focus leaves the editor.

### set_column_editable
`void` **set_column_editable**(column: `int`, editable: `bool`)

If `editable` is `false`, the cells of `column` cannot be edited, for example a key column. Columns are editable by default.

### set_column_expand
`void` **set_column_expand**(column: `int`, expand: `bool`)

If `expand` is `true`, `column` takes a share of the width that the columns leave free.

### set_column_width
`void` **set_column_width**(column: `int`, width: `int`)

Sets the width of `column` in pixels. `0` measures the width from the title and the first rows. The user can drag the right edge of a column title to change it.

### set_filter
`void` **set_filter**(text: `String`, column: `int` = `-1`)

Sets `filter_text` and `filter_column` together, so the rows are filtered once.

### submit_cell_edit
`void` **submit_cell_edit**(value: `Variant`)

Closes the open cell editor and applies `value` to the edited cell: converted to the column type, written to the table if `commit_edits` is `true`, and reported with `cell_edited` if it differs from the cell.

## Example

**GDScript**
```gdscript
var table = DataTable.new()
table.add_column(&"name", TYPE_STRING)
table.add_column(&"hp", TYPE_INT)
table.add_row({ "name": "Archer", "hp": 40 })
table.add_row({ "name": "Knight", "hp": 55 })

var grid = DataTableGrid.new()
grid.table = table
grid.sort_column = table.find_column(&"hp")
grid.cell_edited.connect(func(row, column, value): print(row, " ", column, " = ", value))
add_child(grid)
```

**C#**
```csharp
var table = new DataTable();
table.AddColumn("name", Variant.Type.String);
table.AddColumn("hp", Variant.Type.Int);
table.AddRow(new Godot.Collections.Dictionary { { "name", "Archer" }, { "hp", 40 } });
table.AddRow(new Godot.Collections.Dictionary { { "name", "Knight" }, { "hp", 55 } });

var grid = new DataTableGrid();
grid.Table = table;
grid.SortColumn = table.FindColumn("hp");
grid.CellEdited += (row, column, value) => GD.Print(row, " ", column, " = ", value);
AddChild(grid);
```

## Guides

- [Data grid](Data-Table-Grid)
- [Data tables](Data-Tables)
