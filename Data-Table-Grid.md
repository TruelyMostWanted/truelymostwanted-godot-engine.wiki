# Data grid

![A DataTableGrid showing a sorted table with column titles and row numbers](images/Data-Table-Grid/sorted-grid.png)

The grid above shows a sorted table: look at the arrow in the sorted column title and the row numbers on the left.

Show a [DataTable](Class-DataTable) as a table control: column titles, row numbers, sorting, selection and cell editing. A `DataTableGrid` draws only the visible rows, so a table with 100,000 rows scrolls as fast as one with 100. It follows the signals of the table: change a cell and the grid redraws that cell; add or remove rows and the selection stays on the same rows.

See the [DataTableGrid](Class-DataTableGrid) class reference for every member and [Data tables](Data-Tables) for the table itself.

<!-- toc -->
**Contents**

1\. [Show a table](#show-a-table)<br>
2\. [Sort the view](#sort-the-view)<br>
3\. [Select rows and cells](#select-rows-and-cells)<br>
4\. [Edit cells](#edit-cells)<br>
5\. [Own cell editors](#own-cell-editors)<br>
6\. [Cell colors and tooltips](#cell-colors-and-tooltips)<br>
7\. [Add and remove rows](#add-and-remove-rows)<br>
8\. [Columns](#columns)<br>
9\. [Theme](#theme)<br>
10\. [Platforms](#platforms)<br>
11\. [Further](#further)<br>
12\. [Measurements](#measurements)
<!-- /toc -->

## Show a table

Create a grid, assign the table and add the grid to the scene. The grid fills the space of its parent like any [Control](https://docs.godotengine.org/en/stable/classes/class_control.html).

**GDScript**
```gdscript
var table := DataTable.new()
table.add_column(&"name", TYPE_STRING)
table.add_column(&"hp", TYPE_INT)
table.add_row({ "name": "Archer", "hp": 40 })
table.add_row({ "name": "Knight", "hp": 55 })

var grid := DataTableGrid.new()
grid.table = table
grid.set_anchors_preset(Control.PRESET_FULL_RECT)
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
grid.SetAnchorsPreset(Control.LayoutPreset.FullRect);
AddChild(grid);
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/data_table_grid.hpp>
#include <godot_cpp/classes/data_table.hpp>

Ref<DataTable> table;
table.instantiate();
table->add_column("name", Variant::STRING);
table->add_column("hp", Variant::INT);
Dictionary archer;
archer["name"] = "Archer";
archer["hp"] = 40;
table->add_row(archer);

DataTableGrid *grid = memnew(DataTableGrid);
grid->set_table(table);
grid->set_anchors_preset(Control::PRESET_FULL_RECT);
add_child(grid);
```

Use `column_titles_visible`, `column_types_visible` and `row_numbers_visible` to hide parts of the header and the row numbers.

## Sort the view

A click on a column title sorts the view: ascending, descending, unsorted. Set `sort_column` and `sort_order` in code for the same result. Sorting changes only the order in which the grid shows the rows; the table keeps its order.

**GDScript**
```gdscript
grid.sort_column = table.find_column(&"hp")
grid.sort_order = DataTable.SORT_ORDER_DESCENDING
grid.sort_column = DataTableGrid.SORT_COLUMN_NONE # table order again
```

**C#**
```csharp
grid.SortColumn = table.FindColumn("hp");
grid.SortOrder = DataTable.SortOrder.Descending;
grid.SortColumn = DataTableGrid.SortColumnNone; // table order again
```

**C++ (GDExtension)**
```cpp
grid->set_sort_column(table->find_column("hp"));
grid->set_sort_order(DataTable::SORT_ORDER_DESCENDING);
grid->set_sort_column(DataTableGrid::SORT_COLUMN_NONE); // table order again
```

Row numbers in the methods and signals of the grid are always **table rows**. A **view row** is the position on screen. Convert with `get_view_row()` and `get_table_row()`; without sorting both are the same.

**GDScript**
```gdscript
var top_row: int = grid.get_table_row(0) # the table row shown first
var position: int = grid.get_view_row(5) # where table row 5 is shown
```

**C#**
```csharp
int topRow = grid.GetTableRow(0);
int position = grid.GetViewRow(5);
```

**C++ (GDExtension)**
```cpp
int top_row = grid->get_table_row(0);
int position = grid->get_view_row(5);
```

Editing a cell keeps the rows in place until you sort again, so a row does not jump away under the cursor. To sort the data itself, use `DataTable.sort_rows()`. To get the sorted order without changing the table, use `DataTable.get_sorted_rows()`; a custom table overrides `_get_sorted_rows()` to sort in its own storage.

## Select rows and cells

`select_mode` sets how the user selects:

- `SELECT_MODE_ROW`: one row at a time.
- `SELECT_MODE_ROWS` (default): several rows; `Ctrl` + click toggles a row, `Shift` + click selects a range.
- `SELECT_MODE_CELLS`: a rectangle of cells, as in a spreadsheet.

**GDScript**
```gdscript
grid.select_mode = DataTableGrid.SELECT_MODE_CELLS
grid.select_row(0)
grid.select_row(2, false) # add to the selection
var rows: PackedInt32Array = grid.get_selected_rows()
var cell: Vector2i = grid.get_selected_cell() # x = column, y = table row
grid.selection_changed.connect(func(): print(grid.get_selected_rows()))
```

**C#**
```csharp
grid.SelectMode = DataTableGrid.SelectModeEnum.Cells;
grid.SelectRow(0);
grid.SelectRow(2, false); // add to the selection
int[] rows = grid.GetSelectedRows();
Vector2I cell = grid.GetSelectedCell(); // X = column, Y = table row
grid.SelectionChanged += () => GD.Print(grid.GetSelectedRows());
```

**C++ (GDExtension)**
```cpp
grid->set_select_mode(DataTableGrid::SELECT_MODE_CELLS);
grid->select_row(0);
grid->select_row(2, false); // add to the selection
PackedInt32Array rows = grid->get_selected_rows();
Vector2i cell = grid->get_selected_cell(); // x = column, y = table row
grid->connect("selection_changed", callable_mp(this, &MyNode::_on_selection_changed));
```

`get_selected_cell()` returns `Vector2i(column, row)`, both `-1` if nothing is selected. `is_row_selected()` and `deselect_all()` do the rest.

The keyboard works as in a spreadsheet: arrow keys, `Page Up`, `Page Down`, `Home` and `End` move the cell, `Shift` extends the selection and `Ctrl + A` selects all. `Ctrl + C` copies the selected cells as tab-separated text and `Ctrl + V` pastes such text from the selected cell on, so you can exchange cells with a spreadsheet program. A paste emits `cells_pasted(rows, columns, values)`. A click on empty space emits `empty_clicked`.

## Edit cells

With `editable` on (default), `Enter`, `F2` or a double click opens an editor over the cell. The editor depends on the column type: a `SpinBox` for numbers (with the range of the field), an `OptionButton` for enum fields, a color button for `Color`, a text field for the rest; `bool` cells toggle with a click or `Space`. `Enter` or `Tab` applies, `Escape` cancels. Set `set_column_editable()` to `false` for columns the user must not change, such as keys.

The grid writes the value to the table and emits `cell_edited(row, column, value)`.

**GDScript**
```gdscript
grid.cell_edited.connect(func(row, column, value): print("Cell ", row, "/", column, " = ", value))
grid.set_column_editable(table.find_column(&"id"), false)
grid.edit_cell(0, 1) # open the editor from code
grid.submit_cell_edit(45) # apply a value, as the editor would
```

**C#**
```csharp
grid.CellEdited += (row, column, value) => GD.Print($"Cell {row}/{column} = {value}");
grid.SetColumnEditable(table.FindColumn("id"), false);
grid.EditCell(0, 1); // open the editor from code
grid.SubmitCellEdit(45); // apply a value, as the editor would
```

**C++ (GDExtension)**
```cpp
grid->connect("cell_edited", callable_mp(this, &MyNode::_on_cell_edited));
grid->set_column_editable(table->find_column("id"), false);
grid->edit_cell(0, 1); // open the editor from code
grid->submit_cell_edit(45); // apply a value, as the editor would
```

An own editor reports its current value with `set_cell_edit_value(value)`; the grid applies it on `Enter`, `Tab` or when the focus leaves the editor. Editing a cell of a selected row keeps the row selection.

To route edits through an undo history, set `commit_edits` to `false`. The grid then only emits `cell_edited`; you write the value yourself.

**GDScript**
```gdscript
grid.commit_edits = false
grid.cell_edited.connect(func(row, column, value):
    undo_redo.create_action("Edit cell")
    undo_redo.add_do_method(table, &"set_cell", row, column, value)
    undo_redo.add_undo_method(table, &"set_cell", row, column, table.get_cell(row, column))
    undo_redo.commit_action())
```

**C#**
```csharp
grid.CommitEdits = false;
grid.CellEdited += (row, column, value) =>
{
    Variant oldValue = table.GetCell((int)row, (int)column);
    undoRedo.CreateAction("Edit cell");
    undoRedo.AddDoMethod(Callable.From(() => table.SetCell((int)row, (int)column, value)));
    undoRedo.AddUndoMethod(Callable.From(() => table.SetCell((int)row, (int)column, oldValue)));
    undoRedo.CommitAction();
};
```

**C++ (GDExtension)**
```cpp
grid->set_commit_edits(false);
grid->connect("cell_edited", callable_mp(this, &MyNode::_on_cell_edited)); // write the value in the handler
```

## Own cell editors

Override `_create_cell_editor(row, column)` and return a `Control`. The grid adds it over the cell, focuses it and frees it when the edit ends. The editor calls `submit_cell_edit(value)` to apply a value or `cancel_cell_edit()` to give up. Return `null` for the default editor. If the focus leaves the editor first, the edit is canceled.

**GDScript**
```gdscript
class_name HpGrid
extends DataTableGrid

func _create_cell_editor(row: int, column: int) -> Control:
    if table.get_column_name(column) != &"hp":
        return null
    var slider := HSlider.new()
    slider.min_value = 0
    slider.max_value = 100
    slider.value = table.get_cell(row, column)
    slider.drag_ended.connect(func(changed): submit_cell_edit(slider.value))
    slider.gui_input.connect(func(event):
        if event.is_action_pressed(&"ui_cancel"):
            cancel_cell_edit())
    return slider
```

**C#**
```csharp
public partial class HpGrid : DataTableGrid
{
    public override Control _CreateCellEditor(int row, int column)
    {
        if (Table.GetColumnName(column) != "hp")
        {
            return null;
        }
        var slider = new HSlider { MinValue = 0, MaxValue = 100, Value = (int)Table.GetCell(row, column) };
        slider.DragEnded += changed => SubmitCellEdit(slider.Value);
        slider.GuiInput += @event =>
        {
            if (@event.IsActionPressed("ui_cancel"))
            {
                CancelCellEdit();
            }
        };
        return slider;
    }
}
```

**C++ (GDExtension)**
```cpp
#include <godot_cpp/classes/h_slider.hpp>

class HpGrid : public DataTableGrid {
	GDCLASS(HpGrid, DataTableGrid);

protected:
	static void _bind_methods() {}

public:
	Control *_create_cell_editor(int p_row, int p_column) override {
		if (get_table()->get_column_name(p_column) != StringName("hp")) {
			return nullptr;
		}
		HSlider *slider = memnew(HSlider);
		slider->set_max(100);
		slider->set_value(get_table()->get_cell(p_row, p_column));
		slider->connect("drag_ended", callable_mp(this, &HpGrid::_on_slider_ended).bind(slider));
		return slider;
	}

	void _on_slider_ended(bool p_changed, HSlider *p_slider) { submit_cell_edit(p_slider->get_value()); }
};
```

An `OptionButton` works the same way: connect `item_selected` and call `submit_cell_edit()` with the item's value.

## Cell colors and tooltips

Subclass `DataTableGrid` and override `_get_cell_background_color(row, column)`, `_get_cell_font_color(row, column)` and `_get_cell_tooltip(row, column)` to color cells or show a tooltip, for example red for invalid values. See the [class reference](Class-DataTableGrid) for the return values.

**GDScript**
```gdscript
func _get_cell_font_color(row: int, column: int) -> Color:
    return Color.RED if table.get_cell(row, column) == null else Color(0, 0, 0, 0)
```

## Add and remove rows

`Delete` and `Insert` do not change the table. In an editable grid they emit `rows_removal_requested(rows)` and `row_add_requested(row)`; the owner decides and changes the table. The grid then follows the table signals.

**GDScript**
```gdscript
grid.rows_removal_requested.connect(func(rows):
    for index in range(rows.size() - 1, -1, -1):
        table.remove_rows(rows[index]))
grid.row_add_requested.connect(func(row): table.insert_row(row, { "name": "New" }))
```

**C#**
```csharp
grid.RowsRemovalRequested += rows =>
{
    for (int index = rows.Length - 1; index >= 0; index--)
    {
        table.RemoveRows(rows[index]);
    }
};
grid.RowAddRequested += row => table.InsertRow((int)row, new Godot.Collections.Dictionary { { "name", "New" } });
```

**C++ (GDExtension)**
```cpp
grid->connect("rows_removal_requested", callable_mp(this, &MyNode::_on_rows_removal_requested));
grid->connect("row_add_requested", callable_mp(this, &MyNode::_on_row_add_requested));
```

The rows are in ascending order, so remove from the last to the first to keep the indices valid.

## Columns

The grid measures the width of each column from its title and the first rows. Set it yourself, let a column share the free width, or let the user drag the right edge of a column title.

**GDScript**
```gdscript
grid.set_column_width(0, 80)
grid.set_column_expand(1, true)
grid.set_column_editable(0, false)
```

**C#**
```csharp
grid.SetColumnWidth(0, 80);
grid.SetColumnExpand(1, true);
grid.SetColumnEditable(0, false);
```

**C++ (GDExtension)**
```cpp
grid->set_column_width(0, 80);
grid->set_column_expand(1, true);
grid->set_column_editable(0, false);
```

A width of `0` measures again. `get_column_width()` returns the current width.

## Theme

The grid looks like a `Tree` and has the same kind of theme items: colors (`font_color`, `font_selected_color`, `guide_color`, ...), constants (`h_separation`, `v_separation`), fonts, icons (`checked`, `unchecked`, `sort_ascending`, `sort_descending`) and styles (`panel`, `selected`, `selected_focus`, `cursor`, `hovered`, `title_button_normal`, ...). See the theme properties in the [class reference](Class-DataTableGrid#theme-properties).

In the editor, the grid (`EditorDataTableGrid`) takes the editor theme items of `Tree` and edits cells with the Inspector's property editors (`EditorProperty`) and shows the type icons. This is editor only and not exposed to scripts.

## Platforms

`DataTableGrid` is plain scene code without threads or files: it works on Windows, Linux, macOS, Android, iOS and in the Web export. The clipboard (`Ctrl + C`, `Ctrl + V`) goes through `DisplayServer`. On touch screens a tap selects and a double tap edits.

## Further

- [DataTableGrid](Class-DataTableGrid) class reference
- [DataTable](Class-DataTable) class reference
- [Data tables](Data-Tables): the data behind the grid
- [Data schemas](Data-Schemas): ranges and enums that choose the cell editor

## Measurements

| Operation | Time |
|---|---|
| Scroll DataTableGrid 100,000 rows x 6 columns | 6.90 ms/frame |
| Scroll Tree 500 rows x 6 columns | 6.90 ms/frame |
| Sort the view of 100,000 rows | 36 ms |
| Build a DataTable of 100,000 rows | 159 ms |

Windows, RTX 3080, editor build, playtest pt_479.

Issue: #479
