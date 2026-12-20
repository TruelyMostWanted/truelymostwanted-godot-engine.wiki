# Container Separation

> [!IMPORTANT]
> **VERSION:** [0.3.0](Whats-New-0.3.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#472](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/472)

The space between the children of a container is a theme constant, so in code you had to write `add_theme_constant_override("separation", 12)`. The containers now have properties for it: `separation`, `h_separation`, `v_separation` and, on `MarginContainer`, `margin_left`, `margin_top`, `margin_right` and `margin_bottom`. They show up in the Inspector and work in the editor, in scripts and in animations.

<!-- toc -->
**Contents**

1\. [Separation and margins as properties](#separation-and-margins-as-properties)<br>
2\. [How it works](#how-it-works)<br>
3\. [Set the space between children](#set-the-space-between-children)<br>
4\. [Grid and flow containers](#grid-and-flow-containers)<br>
5\. [Margins](#margins)<br>
6\. [Go back to the theme value](#go-back-to-the-theme-value)<br>
7\. [Further](#further)<br>
&emsp;7.1\. [Reference](#reference)<br>
&emsp;7.2\. [Platforms](#platforms)<br>
8\. [Limitations](#limitations)<br>
9\. [Measurements](#measurements)
<!-- /toc -->

## Separation and margins as properties

In the Inspector, `Separation` and the `Margins` group sit above the Theme Overrides section. The revert arrow next to a value removes the override and shows the theme value again.

![Separation property in the Inspector](images/Container-Separation/separation-property.png)

![Margins group with revert arrow](images/Container-Separation/margins-revert.png)

## How it works

The property is a shortcut for the theme constant override of the same name. Setting it creates the override. Reading it returns the override if there is one, else the value of the theme (also outside the scene tree, then from the default theme). The property itself is not saved: a scene stores only `theme_override_constants/separation`, so old scenes load unchanged and old builds open new scenes.

| Class | Properties |
|---|---|
| `BoxContainer` (`HBoxContainer`, `VBoxContainer`) | `separation` |
| `SplitContainer` (`HSplitContainer`, `VSplitContainer`) | `separation` (minimum, see Limitations) |
| `FlowContainer` (`HFlowContainer`, `VFlowContainer`) | `h_separation`, `v_separation` |
| `GridContainer` | `h_separation`, `v_separation` |
| `MarginContainer` | `margin_left`, `margin_top`, `margin_right`, `margin_bottom` |

## Set the space between children

**GDScript**
```gdscript
var box := VBoxContainer.new()
add_child(box)
box.separation = 12
print(box.separation)
```

**C#**
```csharp
var box = new VBoxContainer();
AddChild(box);
box.Separation = 12;
GD.Print(box.Separation);
```

**C++ (GDExtension)**
```cpp
VBoxContainer *box = memnew(VBoxContainer);
add_child(box);
box->set_separation(12);
print_line(box->get_separation());
```

## Grid and flow containers

**GDScript**
```gdscript
var grid := GridContainer.new()
add_child(grid)
grid.h_separation = 8
grid.v_separation = 16
```

**C#**
```csharp
var grid = new GridContainer();
AddChild(grid);
grid.HSeparation = 8;
grid.VSeparation = 16;
```

**C++ (GDExtension)**
```cpp
GridContainer *grid = memnew(GridContainer);
add_child(grid);
grid->set_h_separation(8);
grid->set_v_separation(16);
```

## Margins

**GDScript**
```gdscript
var margin := MarginContainer.new()
add_child(margin)
margin.margin_left = 24
margin.margin_top = 24
```

**C#**
```csharp
var margin = new MarginContainer();
AddChild(margin);
margin.MarginLeft = 24;
margin.MarginTop = 24;
```

**C++ (GDExtension)**
```cpp
MarginContainer *margin = memnew(MarginContainer);
add_child(margin);
margin->set_margin_left(24);
margin->set_margin_top(24);
```

## Go back to the theme value

In the Inspector the revert arrow removes the override. In code, remove it yourself. Inside the tree, setting the value the theme provides removes the override too.

**GDScript**
```gdscript
box.remove_theme_constant_override("separation")
print(box.separation)
```

**C#**
```csharp
box.RemoveThemeConstantOverride("separation");
GD.Print(box.Separation);
```

**C++ (GDExtension)**
```cpp
box->remove_theme_constant_override("separation");
print_line(box->get_separation());
```

## Further

### Reference

[Container separation properties](Class-Container-Separation-Properties). Test project: [`container-separation`](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine-testing/tree/main/minimal-test-projects/container-separation).

### Platforms

No platform code: Windows, Linux, macOS, Android, iOS and Web.

## Limitations

- Setting or animating the property leaves a saved override (also after an animation ends). A loop like `sep = get_separation()` writes overrides.
- `SplitContainer.separation` is a minimum: the space is the larger of the value and the grabber icon size, and 0 when the dragger is hidden and collapsed.
- Outside the tree the getter returns the override if set, else the project or default theme, not the theme of a later parent. Setting a value outside the tree always creates the override.
- A user script that extends one of these containers and declares its own `separation`, `h_separation`, `v_separation` or `margin_*` member no longer parses (GDScript: member exists in the parent class; C#: CS0108 warning). Rename the member.
- Not covered: `ScrollContainer`, `TabContainer`, `GraphNode`, `Tree`, `ItemList`.
- Upstream Godot may add its own `separation` property later: re-check on every sync.

## Measurements

Debug unit tests, Windows, editor build (numbers from `--test "*ContainerSeparation*"`, filled after the run).

| Check | Expected | Measured |
|---|---|---|
| Getter outside tree (HBoxContainer) | 4 | 4 |
| Saved properties after `set_separation(13)` | 1 override, no proxy | 1 override, no proxy |
| HBox minimum width, 2 children of 10 px, separation 4 -> 20 | 24 -> 40 | 24 -> 40 |
