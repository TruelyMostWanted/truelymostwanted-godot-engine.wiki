# DataGrid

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
&emsp;4.5\. [column_title_clicked(column: `int`, at_position: `Vector2`, mouse_button_index: `int`)](#column_title_clickedcolumn-int-at_position-vector2-mouse_button_index-int)<br>
&emsp;4.6\. [empty_clicked(at_position: `Vector2`, mouse_button_index: `int`)](#empty_clickedat_position-vector2-mouse_button_index-int)<br>
&emsp;4.7\. [row_add_requested(row: `int`)](#row_add_requestedrow-int)<br>
&emsp;4.8\. [rows_removal_requested(rows: `PackedInt32Array`)](#rows_removal_requestedrows-packedint32array)<br>
&emsp;4.9\. [selection_changed()](#selection_changed)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [enum SelectMode](#enum-selectmode)<br>
6\. [Constants](#constants)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [clip_contents](#clip_contents)<br>
&emsp;7.2\. [column_titles_visible](#column_titles_visible)<br>
&emsp;7.3\. [column_types_visible](#column_types_visible)<br>
&emsp;7.4\. [commit_edits](#commit_edits)<br>
&emsp;7.5\. [editable](#editable)<br>
&emsp;7.6\. [focus_mode](#focus_mode)<br>
&emsp;7.7\. [row_numbers_visible](#row_numbers_visible)<br>
&emsp;7.8\. [select_mode](#select_mode)<br>
&emsp;7.9\. [sort_column](#sort_column)<br>
&emsp;7.10\. [sort_order](#sort_order)<br>
&emsp;7.11\. [sortable](#sortable)<br>
&emsp;7.12\. [table](#table)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [_create_cell_editor](#_create_cell_editor)<br>
&emsp;8.2\. [_get_cell_background_color](#_get_cell_background_color)<br>
&emsp;8.3\. [_get_cell_font_color](#_get_cell_font_color)<br>
&emsp;8.4\. [_get_cell_tooltip](#_get_cell_tooltip)<br>
&emsp;8.5\. [cancel_cell_edit](#cancel_cell_edit)<br>
&emsp;8.6\. [deselect_all](#deselect_all)<br>
&emsp;8.7\. [edit_cell](#edit_cell)<br>
&emsp;8.8\. [ensure_cell_visible](#ensure_cell_visible)<br>
&emsp;8.9\. [get_cell_edit_value](#get_cell_edit_value)<br>
&emsp;8.10\. [get_cell_rect](#get_cell_rect)<br>
&emsp;8.11\. [get_column_width](#get_column_width)<br>
&emsp;8.12\. [get_selected_cell](#get_selected_cell)<br>
&emsp;8.13\. [get_selected_rows](#get_selected_rows)<br>
&emsp;8.14\. [get_table_row](#get_table_row)<br>
&emsp;8.15\. [get_view_row](#get_view_row)<br>
&emsp;8.16\. [is_column_editable](#is_column_editable)<br>
&emsp;8.17\. [is_column_expand](#is_column_expand)<br>
&emsp;8.18\. [is_editing](#is_editing)<br>
&emsp;8.19\. [is_row_selected](#is_row_selected)<br>
&emsp;8.20\. [select_cell](#select_cell)<br>
&emsp;8.21\. [select_row](#select_row)<br>
&emsp;8.22\. [set_cell_edit_value](#set_cell_edit_value)<br>
&emsp;8.23\. [set_column_editable](#set_column_editable)<br>
&emsp;8.24\. [set_column_expand](#set_column_expand)<br>
&emsp;8.25\. [set_column_width](#set_column_width)<br>
&emsp;8.26\. [submit_cell_edit](#submit_cell_edit)
<!-- /toc -->

## Description

`DataGrid` draws the cells of its `table`: column titles with the column type and the sort arrow, row numbers, and one line per row. It draws only the visible rows (all rows have the same height), so a table with 100,000 rows scrolls as fast as one with 100. There is no item per cell; the grid reads the cells from the table while drawing and redraws only when the table emits one of its signals.

**Sorting:** a click on a column title sorts the view by that column (ascending, descending, unsorted). Sorting changes only the order in which the grid shows the rows; the table keeps its order. Row indices in the methods and signals are always table rows; use `get_view_row()` and `get_table_row()` to convert.

**Selection:** see `select_mode`. The keyboard moves the selected cell with the arrow keys, `Page Up`, `Page Down`, `Home` and `End`; `Shift` extends the selection and `Ctrl + A` selects everything. `Ctrl + C` copies the selected cells as tab-separated text, the format spreadsheets use; `Ctrl + V` pastes such text from the selected cell on and reports it with one `cells_pasted`.

**Editing:** if `editable` is `true`, `Enter`, `F2` or a double click opens an editor over the cell: a [SpinBox](https://docs.godotengine.org/en/stable/classes/class_spinbox.html) for `int` columns and `float` columns with a range hint, an [OptionButton](https://docs.godotengine.org/en/stable/classes/class_optionbutton.html) for columns with an enum hint, a [ColorPickerButton](https://docs.godotengine.org/en/stable/classes/class_colorpickerbutton.html) for [Color](https://docs.godotengine.org/en/stable/classes/class_color.html) columns, a [TextEdit](https://docs.godotengine.org/en/stable/classes/class_textedit.html) with one line per item for [PackedStringArray](https://docs.godotengine.org/en/stable/classes/class_packedstringarray.html) columns and a [LineEdit](https://docs.godotengine.org/en/stable/classes/class_lineedit.html) for every other type. `bool` cells are check boxes that toggle with a click or `Space`. `Enter` or `Tab` applies the value, `Escape` cancels. Override `_create_cell_editor()` for other editors, and `_get_cell_background_color()`, `_get_cell_font_color()` and `_get_cell_tooltip()` to mark single cells. `Delete` emits `rows_removal_requested` and `Insert` emits `row_add_requested`; the grid does not remove or add rows itself.

**Touch and accessibility:** on a touchscreen, a finger that moves more than `ProjectSettings.gui/common/default_scroll_deadzone` (at least 8 pixels) scrolls the grid and lets it coast; a tap selects the cell and a double tap edits it. Screen readers see a table with column headers and the rows and cells in view.

**GDScript**
```gdscript
var table = DataTable.new()
table.add_column(&"name", TYPE_STRING)
table.add_column(&"hp", TYPE_INT)
table.add_row({ "name": "Archer", "hp": 40 })
table.add_row({ "name": "Knight", "hp": 55 })

var grid = DataGrid.new()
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

var grid = new DataGrid();
grid.Table = table;
grid.SortColumn = table.FindColumn("hp");
grid.CellEdited += (row, column, value) => GD.Print(row, " ", column, " = ", value);
AddChild(grid);
```

## Properties

| Type | Name | Default |
|---|---|---|
| `bool` | [clip_contents](#clip_contents) | `true` |
| `bool` | [column_titles_visible](#column_titles_visible) | `true` |
| `bool` | [column_types_visible](#column_types_visible) | `true` |
| `bool` | [commit_edits](#commit_edits) | `true` |
| `bool` | [editable](#editable) | `true` |
| `Control.FocusMode` | [focus_mode](#focus_mode) | `2` |
| `bool` | [row_numbers_visible](#row_numbers_visible) | `true` |
| `SelectMode` | [select_mode](#select_mode) | `1` |
| `int` | [sort_column](#sort_column) | `-1` |
| `DataTable.SortOrder` | [sort_order](#sort_order) | `0` |
| `bool` | [sortable](#sortable) | `true` |
| `DataTable` | [table](#table) |  |

## Methods

| Return | Signature |
|---|---|
| `Control` | [_create_cell_editor](#_create_cell_editor)(row: `int`, column: `int`) virtual |
| `Color` | [_get_cell_background_color](#_get_cell_background_color)(row: `int`, column: `int`) virtual const |
| `Color` | [_get_cell_font_color](#_get_cell_font_color)(row: `int`, column: `int`) virtual const |
| `String` | [_get_cell_tooltip](#_get_cell_tooltip)(row: `int`, column: `int`) virtual const |
| `void` | [cancel_cell_edit](#cancel_cell_edit)() |
| `void` | [deselect_all](#deselect_all)() |
| `bool` | [edit_cell](#edit_cell)(row: `int`, column: `int`) |
| `void` | [ensure_cell_visible](#ensure_cell_visible)(row: `int`, column: `int`) |
| `Variant` | [get_cell_edit_value](#get_cell_edit_value)() const |
| `Rect2` | [get_cell_rect](#get_cell_rect)(row: `int`, column: `int`) const |
| `int` | [get_column_width](#get_column_width)(column: `int`) const |
| `Vector2i` | [get_selected_cell](#get_selected_cell)() const |
| `PackedInt32Array` | [get_selected_rows](#get_selected_rows)() const |
| `int` | [get_table_row](#get_table_row)(view_row: `int`) const |
| `int` | [get_view_row](#get_view_row)(row: `int`) const |
| `bool` | [is_column_editable](#is_column_editable)(column: `int`) const |
| `bool` | [is_column_expand](#is_column_expand)(column: `int`) const |
| `bool` | [is_editing](#is_editing)() const |
| `bool` | [is_row_selected](#is_row_selected)(row: `int`) const |
| `void` | [select_cell](#select_cell)(row: `int`, column: `int`) |
| `void` | [select_row](#select_row)(row: `int`, single: `bool` = `true`) |
| `void` | [set_cell_edit_value](#set_cell_edit_value)(value: `Variant`) |
| `void` | [set_column_editable](#set_column_editable)(column: `int`, editable: `bool`) |
| `void` | [set_column_expand](#set_column_expand)(column: `int`, expand: `bool`) |
| `void` | [set_column_width](#set_column_width)(column: `int`, width: `int`) |
| `void` | [submit_cell_edit](#submit_cell_edit)(value: `Variant`) |

## Signals

### cell_activated(row: `int`, column: `int`)

Emitted when a cell that cannot be edited is double-clicked or `Enter` is pressed on it.

### cell_clicked(row: `int`, column: `int`, at_position: `Vector2`, mouse_button_index: `int`)

Emitted when a cell is clicked with any mouse button, after the selection changed. Use it to show a context menu for the selected rows.

### cell_edited(row: `int`, column: `int`, value: `Variant`)

Emitted when the user changed a cell by editing or toggling. `value` has the column type. With `commit_edits`, the table already holds the value. A paste emits `cells_pasted` instead.

### cells_pasted(rows: `PackedInt32Array`, columns: `PackedInt32Array`, values: `Array`)

Emitted once per paste (`Ctrl + V`) with every changed cell: the table row, the column and the new value (of the column type) at the same index. Cells that are read-only, unchanged or do not convert are left out. With `commit_edits`, the table already holds the values; without it, the owner applies them, for example as one undo step.

### column_title_clicked(column: `int`, at_position: `Vector2`, mouse_button_index: `int`)

Emitted when a column title is clicked, after sorting (see `sortable`).

### empty_clicked(at_position: `Vector2`, mouse_button_index: `int`)

Emitted when the area below the last row is clicked, for example to show a menu that adds rows.

### row_add_requested(row: `int`)

Emitted when `Insert` is pressed in an `editable` grid. `row` is the table row after the selected cell, or the row count if no cell is selected. The grid does not add the row itself.

### rows_removal_requested(rows: `PackedInt32Array`)

Emitted when `Delete` is pressed in an `editable` grid with selected rows. `rows` are the selected table rows in ascending order. The grid does not remove the rows itself.

### selection_changed()

Emitted when the selected rows or cells, or the selected cell, changed.

## Enumerations

### enum SelectMode

| Constant | Value | Description |
|---|---|---|
| `SELECT_MODE_ROW` | 0 | One row is selected at a time. |
| `SELECT_MODE_ROWS` | 1 | Several rows can be selected: `Ctrl` + click toggles a row, `Shift` + click or `Shift` + arrow selects a range. |
| `SELECT_MODE_CELLS` | 2 | A rectangle of cells is selected, from the cell where the selection started to the selected cell, as in a spreadsheet. |

## Constants

| Constant | Value | Description |
|---|---|---|
| `SORT_COLUMN_NONE` | -1 | The value of `sort_column` for a view in table order. |

## Property Descriptions

### clip_contents
`bool` **clip_contents** = `true`
- `void set_clip_contents(value: bool)`
- `bool is_clipping_contents()`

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

If `true`, edited and pasted values are written to the table. If `false`, the grid only emits `cell_edited` and the owner writes the value, for example through an undo history.

### editable
`bool` **editable** = `true`
- `void set_editable(value: bool)`
- `bool is_editable()`

If `true`, cells can be edited and pasted, and `Delete` and `Insert` emit `rows_removal_requested` and `row_add_requested`.

### focus_mode
`Control.FocusMode` **focus_mode** = `2`
- `void set_focus_mode(value: Control.FocusMode)`
- `Control.FocusMode get_focus_mode()`

### row_numbers_visible
`bool` **row_numbers_visible** = `true`
- `void set_row_numbers_visible(value: bool)`
- `bool is_row_numbers_visible()`

If `true`, the table row numbers (from 1) are shown left of the rows. A click on a row number selects the row.

### select_mode
`SelectMode` **select_mode** = `1`
- `void set_select_mode(value: SelectMode)`
- `SelectMode get_select_mode()`

How rows and cells are selected.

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

### _get_cell_background_color
`Color` **_get_cell_background_color**(row: `int`, column: `int`) virtual const

Returns a background color for the cell, drawn under its text, for example for invalid cells or unsaved edits. A color with an alpha of `0` (the default) draws no background. Called for every drawn cell, so keep it fast.

### _get_cell_font_color
`Color` **_get_cell_font_color**(row: `int`, column: `int`) virtual const

Returns the text color of the cell. A color with an alpha of `0` (the default) uses `font_color` or `font_selected_color`.

### _get_cell_tooltip
`String` **_get_cell_tooltip**(row: `int`, column: `int`) virtual const

Returns the tooltip of the cell, for example a validation message. An empty text (the default) shows the cell text.

### cancel_cell_edit
`void` **cancel_cell_edit**()

Closes the open cell editor without changing the cell. Does nothing if no cell is being edited.

### deselect_all
`void` **deselect_all**()

Deselects all rows and cells and removes the selected cell.

### edit_cell
`bool` **edit_cell**(row: `int`, column: `int`)

Selects the cell and opens its editor. In `SELECT_MODE_ROWS`, a cell of an already selected row keeps the selection and only moves the selected cell to it. A `bool` cell toggles instead. Returns `false` if the grid or the column is not editable (see `editable` and `set_column_editable()`) or no editor could be created.

### ensure_cell_visible
`void` **ensure_cell_visible**(row: `int`, column: `int`)

Scrolls so that the cell at `row` and `column` is visible. With a `column` of `-1`, only scrolls vertically.

### get_cell_edit_value
`Variant` **get_cell_edit_value**() const

Returns the value the open cell editor reported last with `set_cell_edit_value()`, or the cell value when the edit started.

### get_cell_rect
`Rect2` **get_cell_rect**(row: `int`, column: `int`) const

Returns the rectangle of the cell in the grid's coordinates, with the current scrolling. The rectangle can be outside the visible area.

### get_column_width
`int` **get_column_width**(column: `int`) const

Returns the width of `column` in pixels: the width set with `set_column_width()`, or else a width measured from the title and the first rows. Expanding columns (see `set_column_expand()`) are wider on screen by their share of the free width.

### get_selected_cell
`Vector2i` **get_selected_cell**() const

Returns the selected cell, the one the keyboard moves and edits: `x` is the column and `y` the table row. Both are `-1` if no cell is selected.

### get_selected_rows
`PackedInt32Array` **get_selected_rows**() const

Returns the selected table rows in ascending order. In `SELECT_MODE_CELLS`, these are the rows of the selected cells.

### get_table_row
`int` **get_table_row**(view_row: `int`) const

Returns the table row shown at position `view_row` of the grid. Without sorting, both are the same.

### get_view_row
`int` **get_view_row**(row: `int`) const

Returns the position at which the grid shows the table row `row`. Without sorting, both are the same.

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

Selects the cell at `row` and `column` and scrolls to it. In `SELECT_MODE_ROW` and `SELECT_MODE_ROWS`, its row becomes the only selected row. Emits `selection_changed`.

### select_row
`void` **select_row**(row: `int`, single: `bool` = `true`)

Selects the table row `row`. If `single` is `true` (or in `SELECT_MODE_ROW`), the other rows are deselected. In `SELECT_MODE_CELLS`, selects all cells of the row. Emits `selection_changed`.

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

### submit_cell_edit
`void` **submit_cell_edit**(value: `Variant`)

Closes the open cell editor and applies `value` to the edited cell: converted to the column type, written to the table if `commit_edits` is `true`, and reported with `cell_edited` if it differs from the cell.
