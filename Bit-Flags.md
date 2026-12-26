# Bit-Flags

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURE:** [#946](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/946)

A `BitmaskEdit` lets the player switch several things on and off that your game keeps as one number. This page builds the menu of a tower: the player chooses whether it attacks walkers, flyers, swimmers or bosses. Every name is explained in [[Class-BitmaskEdit]].

<!-- toc -->
**Contents**

1\. [Where you see it](#where-you-see-it)<br>
2\. [Data model and files](#data-model-and-files)<br>
3\. [Use it](#use-it)<br>
&emsp;3.1\. [1. Write the names into the project settings](#1-write-the-names-into-the-project-settings)<br>
&emsp;3.2\. [2. Add the control to the menu](#2-add-the-control-to-the-menu)<br>
&emsp;3.3\. [3. Show a tower and keep the choice](#3-show-a-tower-and-keep-the-choice)<br>
&emsp;3.4\. [4. Add buttons for all and none](#4-add-buttons-for-all-and-none)<br>
&emsp;3.5\. [5. Change several towers at once](#5-change-several-towers-at-once)<br>
&emsp;3.6\. [6. Show the layer names of the project](#6-show-the-layer-names-of-the-project)<br>
&emsp;3.7\. [7. Use more than 64 bits](#7-use-more-than-64-bits)<br>
&emsp;3.8\. [8. Make it fit for touch](#8-make-it-fit-for-touch)<br>
&emsp;3.9\. [9. Save the number](#9-save-the-number)<br>
&emsp;3.10\. [10. Use it in your own editor plugin](#10-use-it-in-your-own-editor-plugin)<br>
&emsp;3.11\. [When something goes wrong](#when-something-goes-wrong)<br>
4\. [Example](#example)<br>
5\. [Further](#further)
<!-- /toc -->

## Where you see it

In a game, the control shows a check icon and a name per bit. If several towers are selected and differ, a bit shows a dash.

![Cells with names: Walkers and Swimmers on, Flyers off, Bosses mixed](images/Bit-Flags/screenshot-cells-with-names.png)

In the inspector, you click the start bits instead of typing a number:

![Inspector with 128 bits: cells for value and for high_value, bits 64 and 70 on](images/Bit-Flags/screenshot-inspector-cells.png)

If `names_setting` points to nothing, the scene dock shows a warning:

![Scene dock with a yellow warning triangle beside the BitmaskEdit named Bits](images/Bit-Flags/screenshot-scene-dock-warning.png)

## Data model and files

One number holds all choices. Each bit has its own value, and the number is their sum:

| Bit | Name | Value |
|---|---|---|
| 1 | Walkers | 1 |
| 2 | Flyers | 2 |
| 3 | Swimmers | 4 |
| 4 | Bosses | 8 |

A tower that attacks walkers and swimmers has the number 5, which is `1 + 4`.

The names are in `project.godot`, the menu saves only the path to them:

```
[game]
targets=PackedStringArray("Walkers", "Flyers", "Swimmers", "Bosses")
```

## Use it

### 1. Write the names into the project settings

Open **Project > Project Settings**, turn on **Advanced Settings**, type `game/targets`, choose the type `PackedStringArray` and click **Add**. Then add the four names to the list, in the order of the bits.

Add new names only at the end. If you change the order, old save games mean something else.

### 2. Add the control to the menu

Add a `BitmaskEdit` named `Targets` and set it up in the inspector, or in a script:

**GDScript**
```gdscript
# tower_menu.gd
extends PanelContainer

@onready var targets: BitmaskEdit = %Targets

func _ready() -> void:
	targets.names_setting = "game/targets"
	targets.names_visible = true
	targets.unnamed_bits_visible = false
	targets.columns = 2
```

**C#**
```csharp
// TowerMenu.cs
using Godot;

public partial class TowerMenu : PanelContainer
{
    private BitmaskEdit _targets;

    public override void _Ready()
    {
        _targets = GetNode<BitmaskEdit>(path: "%Targets");
        _targets.NamesSetting = "game/targets";
        _targets.NamesVisible = true;
        _targets.UnnamedBitsVisible = false;
        _targets.Columns = 2;
    }
}
```

- `unnamed_bits_visible = false` hides bits 5 to 32, because they have no name.
- With `names_visible = false`, the cells are small and show only numbers. The name is then the tooltip.
- Do the names belong only to this menu? Set `bit_names` instead and leave out step 1.

### 3. Show a tower and keep the choice

The tower has the number, and it checks an enemy with one line. `kind` is the bit number from the table above.

```gdscript
# tower.gd
class_name Tower
extends Node2D

@export_flags("Walkers", "Flyers", "Swimmers", "Bosses") var targets := 5

func can_attack(kind: int) -> bool:
	return targets & (1 << (kind - 1)) != 0
```

```csharp
// Tower.cs
using Godot;

public partial class Tower : Node2D
{
    [Export(hint: PropertyHint.Flags, hintString: "Walkers,Flyers,Swimmers,Bosses")]
    public long Targets { get; set; } = 5;

    public bool CanAttack(int kind)
    {
        return (Targets & (1L << (kind - 1))) != 0;
    }
}
```

In the menu, show the number of the tower and write it back when the player changes it:

```gdscript
var tower: Tower

func open(selected: Tower) -> void:
	tower = selected
	targets.value = tower.targets
	show()
	targets.grab_focus()  # for players with a keyboard or gamepad

func _on_targets_value_changed(value: int) -> void:
	tower.targets = value
```

```csharp
private Tower _tower;

public void Open(Tower selected)
{
    _tower = selected;
    _targets.Value = _tower.Targets;
    Show();
    _targets.GrabFocus();  // for players with a keyboard or gamepad
}

private void OnTargetsValueChanged(long value)
{
    _tower.Targets = value;
}
```

Connect the signal `value_changed` to that function. It comes only from the player, not from `targets.value = ...` in your script.

To read or set one bit, use its number:

```gdscript
if targets.get_bit_value(2):
	print(targets.get_bit_name(2))  # Flyers
targets.set_bit_value(4, true)      # Bosses on
```

```csharp
if (_targets.GetBitValue(bitNumber: 2))
{
    GD.Print(_targets.GetBitName(bitNumber: 2));  // Flyers
}
_targets.SetBitValue(bitNumber: 4, value: true);  // Bosses on
```

To show the choice without letting the player change it, set `editable = false`.

### 4. Add buttons for all and none

The control has no such buttons. Add two of your own. A script change is silent, so write the number to the tower too:

```gdscript
func _on_all_pressed() -> void:
	targets.value = 15  # 1 + 2 + 4 + 8
	tower.targets = targets.value

func _on_none_pressed() -> void:
	targets.value = 0
	tower.targets = targets.value
```

```csharp
private void OnAllPressed()
{
    _targets.Value = 15;  // 1 + 2 + 4 + 8
    _tower.Targets = _targets.Value;
}

private void OnNonePressed()
{
    _targets.Value = 0;
    _tower.Targets = _targets.Value;
}
```

### 5. Change several towers at once

Give `show_values()` the numbers of all selected towers. A bit that is on in only some of them shows a dash.

Use `bit_toggled` here, not `value_changed`: it says which bit to change, so everything else in each tower stays as it is.

```gdscript
var towers: Array[Tower]

func open_all(selected: Array[Tower]) -> void:
	towers = selected
	var values := PackedInt64Array()
	for tower in towers:
		values.append(tower.targets)
	targets.show_values(values)
	show()

func _on_targets_bit_toggled(bit_number: int, toggled_on: bool) -> void:
	var bit := 1 << (bit_number - 1)
	for tower in towers:
		if toggled_on:
			tower.targets |= bit
		else:
			tower.targets &= ~bit
```

```csharp
private Tower[] _towers;

public void OpenAll(Tower[] selected)
{
    _towers = selected;
    var values = new long[_towers.Length];
    for (int i = 0; i < _towers.Length; i++)
    {
        values[i] = _towers[i].Targets;
    }
    _targets.ShowValues(values: values);
    Show();
}

private void OnTargetsBitToggled(long bitNumber, bool toggledOn)
{
    long bit = 1L << (int)(bitNumber - 1);
    foreach (Tower tower in _towers)
    {
        tower.Targets = toggledOn ? tower.Targets | bit : tower.Targets & ~bit;
    }
}
```

This also works for a single tower, so one menu needs only this way. A click on a dash turns the bit on for all, the next click turns it off.

### 6. Show the layer names of the project

The names of the collision layers are in the project settings already. Use their group as the path:

```gdscript
layers.names_setting = "layer_names/2d_physics"
layers.value = body.collision_mask
layers.value_changed.connect(func(value: int) -> void: body.collision_mask = value)
```

```csharp
layers.NamesSetting = "layer_names/2d_physics";
layers.Value = body.CollisionMask;
layers.ValueChanged += (value) => body.CollisionMask = (uint)value;
```

The inspector suggests these groups. For the render layers, set `bit_count = 20`.

### 7. Use more than 64 bits

A number in Godot has 64 bits. Set `bit_count` up to 128 and read bits 65 to 128 from `high_value`:

```gdscript
unlocks.bit_count = 96
unlocks.columns = 16
unlocks.value = save.unlocks
unlocks.high_value = save.high_unlocks
unlocks.value_changed.connect(_on_unlocks_value_changed)

func _on_unlocks_value_changed(value: int) -> void:
	save.unlocks = value
	save.high_unlocks = unlocks.high_value
```

```csharp
unlocks.BitCount = 96;
unlocks.Columns = 16;
unlocks.Value = save.Unlocks;
unlocks.HighValue = save.HighUnlocks;
unlocks.ValueChanged += (value) =>
{
    save.Unlocks = value;
    save.HighUnlocks = unlocks.HighValue;
};
```

- `get_bit_value(70)` works without any calculation.
- If bit 64 is on, `value` is negative. The bits are still right.
- `show_values()` covers bits 1 to 64. For a bit above, call `set_bit_mixed()`.

### 8. Make it fit for touch

A tap switches a bit, swiping scrolls the page. Make the cells larger and use one column for names, or up to 7 columns for numbers on a screen of 360 px:

```gdscript
targets.add_theme_constant_override("cell_height", 44)
targets.columns = 1
```

```csharp
_targets.AddThemeConstantOverride(name: "cell_height", constant: 44);
_targets.Columns = 1;
```

Touch has no tooltips. If a name is cut there, raise the theme constant `name_max_width`.

### 9. Save the number

Scenes, resources and `ConfigFile` keep every bit:

```gdscript
config.set_value("tower", "targets", tower.targets)
tower.targets = config.get_value("tower", "targets", 5)
```

```csharp
config.SetValue(section: "tower", key: "targets", value: tower.Targets);
tower.Targets = config.GetValue(section: "tower", key: "targets", @default: 5).AsInt64();
```

JSON is different: Godot reads its numbers as `float`, so above bit 53 some bits are lost. Save the number as text there:

```gdscript
var json := JSON.stringify({"unlocks": str(save.unlocks)})
var data: Dictionary = JSON.parse_string(json)
save.unlocks = int(data["unlocks"])
```

```csharp
string text = save.Unlocks.ToString();
save.Unlocks = long.Parse(s: text);
```

### 10. Use it in your own editor plugin

The control takes its colors from the theme, so it fits the editor too. This row shows `targets` in the inspector with the names of the project settings:

```gdscript
# targets_property.gd
@tool
extends EditorProperty

var edit := BitmaskEdit.new()

func _init() -> void:
	edit.names_setting = "game/targets"
	edit.names_visible = true
	edit.unnamed_bits_visible = false
	edit.columns = 2
	edit.value_changed.connect(_on_edit_value_changed)
	add_child(edit)
	add_focusable(edit)

func _update_property() -> void:
	edit.value = get_edited_object()[get_edited_property()]

func _on_edit_value_changed(value: int) -> void:
	emit_changed(get_edited_property(), value)
```

```csharp
// TargetsProperty.cs
#if TOOLS
using Godot;

[Tool]
public partial class TargetsProperty : EditorProperty
{
    private readonly BitmaskEdit _edit = new();

    public TargetsProperty()
    {
        _edit.NamesSetting = "game/targets";
        _edit.NamesVisible = true;
        _edit.UnnamedBitsVisible = false;
        _edit.Columns = 2;
        _edit.ValueChanged += (value) => EmitChanged(property: GetEditedProperty(), value: value);
        AddChild(node: _edit);
        AddFocusable(control: _edit);
    }

    public override void _UpdateProperty()
    {
        _edit.Value = GetEditedObject().Get(property: GetEditedProperty()).AsInt64();
    }
}
#endif
```

Add the row with an `EditorInspectorPlugin`, as for every own property editor.

### When something goes wrong

| What you see | Why | What to do |
|---|---|---|
| The cells show numbers instead of names, and the scene dock warns | `names_setting` points to nothing, such as `game/target` | Correct the path |
| The control is empty, and the scene dock warns | No bit has a name, and `unnamed_bits_visible` is `false` | Add names, or show the bits |
| An error in the console, and nothing changes | A bit number below 1 or above `bit_count` | Count from 1. Raise `bit_count` if you need more |
| The wrong enemy is attacked in C# | `1 << 40` is an `int` in C# and gives 256 | Write `1L << 40` |
| `value_changed` does not come | A script changed the number, not the player | Call your function yourself, as in step 4 |

## Example

The tower menu as a scene, in GDScript and C#: [minimal-test-projects/bit-flags](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/946-feature-bitmask-edit/minimal-test-projects/bit-flags).

## Further

- Works the same on Windows, Linux, macOS, Android, iOS and the web.
- Names go through the translations of your game. In languages written from right to left, the cells run that way too.
- A screen reader reads the name or number of a cell and "on", "off" or "mixed".
- For tags on nodes, see [#922](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/922). Godot keeps its 32 collision layers: [#945](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/945) (more layers) is on hold, and this control does not depend on it. Guide for tags: [Node Tags](Node-Tags).
- Issue: [#946](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/946)
