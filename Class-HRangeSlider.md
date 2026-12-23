# HRangeSlider

> [!IMPORTANT]
> **VERSION:** [0.4.0](Planned-Version-0.4.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURE:** [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316)

**Inherits:** [RangeSlider](Class-RangeSlider) < [Interval](Class-Interval) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

A horizontal slider with two handles that goes from left to right.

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

- **Does:** lays the slider along its width. Everything else is [RangeSlider](Class-RangeSlider).
- **Does not:** stand upright (that is [VRangeSlider](Class-VRangeSlider)).
- **Used by:** game menus, such as the price filter of a shop.
- **Data model:** none of its own, all values are in `Interval` and `RangeSlider`.

## Description

`lower_value` is on the left. In languages written from right to left, the slider is mirrored and `lower_value` is on the right. The left and right arrow keys move a handle, up and down leave the slider. Its height stays as small as the handles need it, its width comes from your layout. For that, `size_flags_vertical` is `SIZE_SHRINK_BEGIN` from the start, as in `HSlider`.

Properties, methods, signals and invalid input are on the pages of [RangeSlider](Class-RangeSlider) (input, look, ticks) and [Interval](Class-Interval) (range and values). Use it only on the main thread. It works the same on all platforms and on the web.

## Theme Properties

The names are on the page of [RangeSlider](Class-RangeSlider#theme-properties). An item that no theme sets for `HRangeSlider` comes from `HSlider`.

## Decisions

### Why two classes and not one with an orientation?

Godot does it the same way with `HSlider` and `VSlider`, so both are found next to each other in the dialog for new nodes.

## Example

**GDScript**
```gdscript
@onready var price: HRangeSlider = %PriceSlider

func _ready() -> void:
	price.max_value = 100000
	price.set_values(1000, 25000)
```

**C#**
```csharp
public override void _Ready()
{
    var price = GetNode<HRangeSlider>(path: "%PriceSlider");
    price.MaxValue = 100000;
    price.SetValues(lower: 1000, upper: 25000);
}
```

## Guides

- [Range-Sliders](Range-Sliders)
