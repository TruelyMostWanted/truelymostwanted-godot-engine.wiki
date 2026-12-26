# BitmaskEdit

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#946](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/946)

**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A control with one cell per bit, for the player to switch bit flags.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [bit_toggled(bit_number: `int`, toggled_on: `bool`)](#bit_toggledbit_number-int-toggled_on-bool)<br>
&emsp;5.2\. [value_changed(value: `int`)](#value_changedvalue-int)<br>
6\. [Theme Properties](#theme-properties)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [bit_count](#bit_count)<br>
&emsp;7.2\. [bit_names](#bit_names)<br>
&emsp;7.3\. [columns](#columns)<br>
&emsp;7.4\. [editable](#editable)<br>
&emsp;7.5\. [focus_mode](#focus_mode)<br>
&emsp;7.6\. [high_value](#high_value)<br>
&emsp;7.7\. [mouse_filter](#mouse_filter)<br>
&emsp;7.8\. [names_setting](#names_setting)<br>
&emsp;7.9\. [names_visible](#names_visible)<br>
&emsp;7.10\. [unnamed_bits_visible](#unnamed_bits_visible)<br>
&emsp;7.11\. [value](#value)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [get_bit_name](#get_bit_name)<br>
&emsp;8.2\. [get_bit_value](#get_bit_value)<br>
&emsp;8.3\. [is_bit_mixed](#is_bit_mixed)<br>
&emsp;8.4\. [set_bit_mixed](#set_bit_mixed)<br>
&emsp;8.5\. [set_bit_value](#set_bit_value)<br>
&emsp;8.6\. [show_values](#show_values)<br>
9\. [Decisions](#decisions)<br>
10\. [Example](#example)<br>
11\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** shows up to 128 bits as cells, lets a player switch them, and reports each change.
- **Does not:** store the names of layers (that is [ProjectSettings](https://docs.godotengine.org/en/stable/classes/class_projectsettings.html)), give nodes tags ([#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)), add collision layers ([#945](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/945), on hold), or open itself in a menu ([MenuButton](https://docs.godotengine.org/en/stable/classes/class_menubutton.html) has check items for that).
- **Used by:** game menus, the user's scripts, editor plugins.
- **Data model:** [#946](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/946), model `BitmaskEdit`

## Description

Use `BitmaskEdit` in a menu where the player switches several things on and off that the game keeps as one number, such as the enemies a tower attacks. The sketches are in the mockup of [#946](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/946).

- **Bit numbers:** bits count from 1, as in [set_collision_layer_value()](https://docs.godotengine.org/en/stable/classes/class_collisionobject2d.html). Bit 1 has the value 1, bit 2 the value 2, bit 3 the value 4.
- **More than 64 bits:** an `int` has 64 bits. Bits 65 to 128 are in [high_value](#high_value). If bit 64 is on, `value` is negative. That is normal, the bits are right.
- **Names:** a cell takes its name from [bit_names](#bit_names), then from [names_setting](#names_setting). Without a name it shows the bit number.
- **Two looks:** small cells with numbers as in the inspector, or cells with a check icon and the name, see [names_visible](#names_visible). In a number cell, the name is the tooltip.
- **Long names:** a name wider than the theme constant `name_max_width` is cut with "…". The tooltip shows it in full. Touch has no tooltips: use fewer columns and a larger `name_max_width` there.
- **Mixed:** a bit that is on in some units and off in others shows a dash, in a number cell also a thin frame, see [show_values](#show_values). In `value` it counts as off. A click turns it on. The mixed state is not saved.
- **Bits that are not shown** keep their state: those above [bit_count](#bit_count) and those hidden by [unnamed_bits_visible](#unnamed_bits_visible).
- **Mouse:** a click switches a bit. Hold and drag to give all bits on the way the same state.
- **Touch:** a tap switches a bit when the finger lifts. Swiping scrolls the page and switches nothing.
- **Keyboard and gamepad:** arrows move from cell to cell, at the edge they leave the control. Enter, Space or gamepad A switch. Tab goes to the next control. Call `grab_focus()` when the menu opens.
- **Screen reader:** reads the name or number of a cell and "on", "off" or "mixed".
- **Languages:** names go through the translations of the game. In languages written from right to left, the cells run from right to left.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `int` | [bit_count](#bit_count) = `32` |
| 0.4.0 | `PackedStringArray` | [bit_names](#bit_names) = `PackedStringArray()` |
| 0.4.0 | `int` | [columns](#columns) = `8` |
| 0.4.0 | `bool` | [editable](#editable) = `true` |
| 0.4.0 | `FocusMode` | [focus_mode](#focus_mode) = `2` (overrides `Control`) |
| 0.4.0 | `int` | [high_value](#high_value) = `0` |
| 0.4.0 | `MouseFilter` | [mouse_filter](#mouse_filter) = `1` (overrides `Control`) |
| 0.4.0 | `String` | [names_setting](#names_setting) = `""` |
| 0.4.0 | `bool` | [names_visible](#names_visible) = `false` |
| 0.4.0 | `bool` | [unnamed_bits_visible](#unnamed_bits_visible) = `true` |
| 0.4.0 | `int` | [value](#value) = `0` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `String` | [get_bit_name](#get_bit_name)(bit_number: `int`) const |
| 0.4.0 | `bool` | [get_bit_value](#get_bit_value)(bit_number: `int`) const |
| 0.4.0 | `bool` | [is_bit_mixed](#is_bit_mixed)(bit_number: `int`) const |
| 0.4.0 | `void` | [set_bit_mixed](#set_bit_mixed)(bit_number: `int`, mixed: `bool`) |
| 0.4.0 | `void` | [set_bit_value](#set_bit_value)(bit_number: `int`, value: `bool`) |
| 0.4.0 | `void` | [show_values](#show_values)(values: `PackedInt64Array`) |

## Signals

### bit_toggled(bit_number: `int`, toggled_on: `bool`)

Emitted when the player switches a bit, before `value_changed`. `value` and `high_value` are already new. When the mouse drags over several cells, it is emitted once per bit. Not emitted when a script changes a bit.

### value_changed(value: `int`)

Emitted each time the player switches a bit, also one above 64. `value` holds bits 1 to 64, read `high_value` for the others. Not emitted when a script changes a bit.

## Theme Properties

| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `int` | cell_height = `32` | Minimum height of a cell in pixels, and minimum width of a number cell. Use 44 for touch. A negative number counts as 0. |
| 0.4.0 | `int` | h_separation = `4` | Space between two cells in a row. A negative number counts as 0. |
| 0.4.0 | `int` | v_separation = `4` | Space between two rows. A negative number counts as 0. |
| 0.4.0 | `int` | name_max_width = `200` | Widest name in pixels before it is cut. If the control is wider than it has to be, the cells share the room and show more. A negative number counts as 0. |
| 0.4.0 | `Color` | font_color, font_disabled_color = as in `Button` | Text of a cell: off, read-only. |
| 0.4.0 | `Color` | font_hover_color = `Color(1, 1, 1, 1)` | Text of a cell that is off and under the mouse, of a mixed cell, and of a name that is on. |
| 0.4.0 | `Color` | font_on_color = `Color(0.1, 0.1, 0.1, 1)` | Text of a number cell that is on. Read-only, it is drawn at 80 % of its alpha. |
| 0.4.0 | `Font` | font = project font | Font of numbers and names. |
| 0.4.0 | `int` | font_size = project size | Size of numbers and names. |
| 0.4.0 | `Texture2D` | checked, unchecked, indeterminate, each also with `_disabled` = as in `PopupMenu` | Icon in front of a name. `indeterminate` is the mixed state. |
| 0.4.0 | `StyleBox` | off, disabled, focus = as in `Button` | Background of a number cell: off, read-only. `focus` is the frame of the current cell in both looks. A number cell that is on also gets a thin line inside of the frame, in `font_on_color`, so the frame stays visible on it. A `StyleBoxEmpty` removes both. |
| 0.4.0 | `StyleBox` | hover = as in `Button`, but `Color(0.225, 0.225, 0.225, 0.9)` | Background of a number cell that is off and under the mouse. |
| 0.4.0 | `StyleBox` | on = `Color(1, 1, 1, 0.72)`, on_disabled = `Color(1, 1, 1, 0.3)` | Background of a number cell that is on, and the same read-only. |
| 0.4.0 | `StyleBox` | mixed = as `off`, with a frame of 1 px in `Color(1, 1, 1, 0.55)` | Background of a mixed number cell. The dash is drawn on top. |

## Property Descriptions

### bit_count
`int` **bit_count** = `32`
- `void set_bit_count(value: int)`
- `int get_bit_count()`

How many bits the control has, from 1 to 128. Bits above it are not shown and keep their state. On invalid input: a number below 1 or above 128 gives an error in the console and changes nothing.

### bit_names
`PackedStringArray` **bit_names** = `PackedStringArray()`
- `void set_bit_names(value: PackedStringArray)`
- `PackedStringArray get_bit_names()`

Own names, the first one for bit 1. They win over `names_setting`. On invalid input: an empty text counts as no name, so `names_setting` or the number is used. Names above `bit_count` are kept, but not shown. Too short a list is fine.

### columns
`int` **columns** = `8`
- `void set_columns(value: int)`
- `int get_columns()`

Cells per row, from 1 to 128. On invalid input: a number below 1 or above 128 gives an error in the console and changes nothing.

### editable
`bool` **editable** = `true`
- `void set_editable(value: bool)`
- `bool is_editable()`

If `false`, all cells are grey and take no focus. The bits stay readable, and a script can still change them. Switching it off sets `focus_mode` to `FOCUS_NONE`, switching it on sets `FOCUS_ALL`. An own `focus_mode` is lost then, so set it again. (decided by me, 2026-12-22) No input is invalid.

### focus_mode
`FocusMode` **focus_mode** = `2`

The property of `Control`, with another default: `FOCUS_ALL`, so a click, the keyboard and a gamepad can focus the cells. Changing [editable](#editable) sets it again. On invalid input: as in `Control`. (decided by me, 2026-12-22)

### high_value
`int` **high_value** = `0`
- `void set_high_value(value: int)`
- `int get_high_value()`

Bits 65 to 128: bit 65 has the value 1, bit 66 the value 2. Setting it emits no signal and ends the mixed state of these bits. The inspector shows it only if `bit_count` is above 64. No input is invalid.

### mouse_filter
`MouseFilter` **mouse_filter** = `1`

The property of `Control`, with another default: `MOUSE_FILTER_PASS`, so a swipe that starts on a cell still scrolls the page. On invalid input: as in `Control`. (decided by me, 2026-12-22)

### names_setting
`String` **names_setting** = `""`
- `void set_names_setting(value: String)`
- `String get_names_setting()`

Path in the project settings that holds the names. Two forms work:

- A group with one setting per bit: `layer_names/2d_physics` reads `layer_names/2d_physics/layer_1`, `layer_2` and so on. The inspector suggests these groups, also the node tags in `layer_names/node_tags` ([#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922)).
- One setting with a list of texts (`PackedStringArray` or `Array`), such as `game/targets`.

If the setting changes, the names change at once. On invalid input: if the path does not exist or holds something else, the bits have no names from there. There is no error, but the scene dock shows a warning.

### names_visible
`bool` **names_visible** = `false`
- `void set_names_visible(value: bool)`
- `bool are_names_visible()`

If `true`, each cell shows a check icon and its name. If `false`, it shows only the bit number, and the name is the tooltip. No input is invalid.

### unnamed_bits_visible
`bool` **unnamed_bits_visible** = `true`
- `void set_unnamed_bits_visible(value: bool)`
- `bool are_unnamed_bits_visible()`

If `false`, bits without a name have no cell, and the others close the gap. They keep their state. If no bit has a name, the control is empty and the scene dock shows a warning. No input is invalid.

### value
`int` **value** = `0`
- `void set_value(value: int)`
- `int get_value()`

Bits 1 to 64 as one number. Setting it emits no signal and ends the mixed state of these bits. All bits are kept, also those above `bit_count`. The inspector shows cells instead of a number. No input is invalid: a negative number has bit 64 on.

## Method Descriptions

### get_bit_name
`String` **get_bit_name**(bit_number: `int`) const

Returns the name of the bit, not translated, or an empty text if it has none. On invalid input: a number below 1 or above `bit_count` gives an error in the console and an empty text.

### get_bit_value
`bool` **get_bit_value**(bit_number: `int`) const

Returns `true` if the bit is on. A mixed bit gives `false`. On invalid input: a number below 1 or above `bit_count` gives an error in the console and `false`.

### is_bit_mixed
`bool` **is_bit_mixed**(bit_number: `int`) const

Returns `true` if the bit is mixed. On invalid input: a number below 1 or above `bit_count` gives an error in the console and `false`.

### set_bit_mixed
`void` **set_bit_mixed**(bit_number: `int`, mixed: `bool`)

Shows the bit as mixed and turns it off in the value. With `false`, it ends the mixed state and the bit is off. A bit that is not mixed stays as it is then. Emits no signal. Use it for bits above 64, [show_values](#show_values) does the rest. On invalid input: a number below 1 or above `bit_count` gives an error in the console and changes nothing.

### set_bit_value
`void` **set_bit_value**(bit_number: `int`, value: `bool`)

Turns one bit on or off and ends its mixed state. Emits no signal. On invalid input: a number below 1 or above `bit_count` gives an error in the console and changes nothing.

### show_values
`void` **show_values**(values: `PackedInt64Array`)

Shows bits 1 to 64 of several numbers at once, one number per unit. A bit that is on in all of them is on, off in all of them is off, anything else is mixed. Bits above 64 do not change. Emits no signal. On invalid input: an empty list turns bits 1 to 64 off, without an error.

## Decisions

| Question | Decision | Example |
|---|---|---|
| Does a script count from 0 or from 1? | From 1, as the cells and `set_collision_layer_value()` do. (decided by the agent, 2026-12-19) | `targets.set_bit_value(2, true)` turns on Flyers, the second cell. |
| How do I read more than 64 bits? | `value` for 1 to 64, `high_value` for 65 to 128. (decided by the agent, 2026-12-19) | `get_bit_value(70)` works without any calculation. |
| Why `names_setting` and not an enum of the layer groups? | Own flags have own settings, and later groups work too. (decided by the agent, 2026-12-19) | `targets.names_setting = "game/targets"` |
| What wins, the script or the project settings? | The script, bit by bit. (decided by the agent, 2026-12-19) | `bit_names = ["Ground"]` renames only the first bit. |
| Why two signals? | One number is enough for one unit. Several units need to know which bit changed. (decided by the agent, 2026-12-19) | `bit_toggled(2, true)`: turn on Flyers in each tower. |
| How do I show several units? | `show_values()` with all their numbers. (decided by the agent, 2026-12-19) | `show_values([5, 4])`: Swimmers on, Walkers mixed. |
| What does a click on a mixed bit do? | It turns the bit on. The next click turns it off. (decided by the agent, 2026-12-19) | Walkers mixed, one click: all towers attack walkers. |
| Does the signal carry a long list for 128 bits? | No, only `value`. Most masks fit into 64 bits. (decided by the agent, 2026-12-19) | `targets.high_value` in the same function. |
| Is the cell size a property? | No, a theme constant, as in `SpinBox`. (decided by the agent, 2026-12-19) | `targets.add_theme_constant_override("cell_height", 44)` |

## Example

**GDScript**
```gdscript
@onready var targets: BitmaskEdit = $Targets

func _ready() -> void:
	targets.bit_names = ["Walkers", "Flyers", "Swimmers", "Bosses"]
	targets.unnamed_bits_visible = false
	targets.names_visible = true
	targets.columns = 2
	targets.value = 5  # Walkers and Swimmers
	targets.value_changed.connect(_on_targets_value_changed)

func _on_targets_value_changed(value: int) -> void:
	print(value)  # 7 after a click on Flyers
```

**C#**
```csharp
public override void _Ready()
{
    var targets = GetNode<BitmaskEdit>(path: "Targets");
    targets.BitNames = new[] { "Walkers", "Flyers", "Swimmers", "Bosses" };
    targets.UnnamedBitsVisible = false;
    targets.NamesVisible = true;
    targets.Columns = 2;
    targets.Value = 5;  // Walkers and Swimmers
    targets.ValueChanged += OnTargetsValueChanged;
}

private void OnTargetsValueChanged(long value)
{
    GD.Print(value);  // 7 after a click on Flyers
}
```

## Guides

- [Node Tags](Node-Tags)
- [Bit-Flags](Bit-Flags)
