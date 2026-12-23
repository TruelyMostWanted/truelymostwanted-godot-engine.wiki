# VRangeSlider

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316)

**Inherits:** [RangeSlider](Class-RangeSlider) < [Interval](Class-Interval) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A vertical slider with two handles that goes from bottom to top.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Theme Properties](#theme-properties)<br>
4\. [Decisions](#decisions)<br>
&emsp;4.1\. [Why two classes and not one with an orientation?](#why-two-classes-and-not-one-with-an-orientation)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** stands the slider along its height. Everything else is [RangeSlider](Class-RangeSlider).
- **Does not:** lie (that is [HRangeSlider](Class-HRangeSlider)).
- **Used by:** game menus, such as the levels that may join a match.
- **Data model:** none of its own, all values are in `Interval` and `RangeSlider`.

## Description

`lower_value` is at the bottom, also in languages written from right to left. The up and down arrow keys move a handle, left and right leave the slider. Its width stays as small as the handles need it, its height comes from your layout. For that, `size_flags_horizontal` is `SIZE_SHRINK_BEGIN` from the start, as in `VSlider`.

Properties, methods, signals and invalid input are on the pages of [RangeSlider](Class-RangeSlider) (input, look, ticks) and [Interval](Class-Interval) (range and values). Use it only on the main thread. It works the same on all platforms and on the web.

## Theme Properties

The names are on the page of [RangeSlider](Class-RangeSlider#theme-properties). An item that no theme sets for `VRangeSlider` comes from `VSlider`.

## Decisions

### Why two classes and not one with an orientation?

Godot does it the same way with `HSlider` and `VSlider`, so both are found next to each other in the dialog for new nodes.

## Example
**GDScript**
```gdscript
@onready var level: VRangeSlider = %LevelSlider

func _ready() -> void:
	level.max_value = 60
	level.set_values(10, 30)
```

**C#**
```csharp
public override void _Ready()
{
    var level = GetNode<VRangeSlider>(path: "%LevelSlider");
    level.MaxValue = 60;
    level.SetValues(lower: 10, upper: 30);
}
```

## Guides
- [Range-Sliders](Range-Sliders)
