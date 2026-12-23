# Interval

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316)

**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

**Inherited By:** [RangeSlider](Class-RangeSlider)

Abstract base class for controls that show or pick a lower and an upper value inside one range.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [lower_value_changed(value: `float`)](#lower_value_changedvalue-float)<br>
&emsp;5.2\. [upper_value_changed(value: `float`)](#upper_value_changedvalue-float)<br>
&emsp;5.3\. [values_changed(lower: `float`, upper: `float`)](#values_changedlower-float-upper-float)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [exp_edit](#exp_edit)<br>
&emsp;6.2\. [lower_value](#lower_value)<br>
&emsp;6.3\. [max_value](#max_value)<br>
&emsp;6.4\. [min_distance](#min_distance)<br>
&emsp;6.5\. [min_value](#min_value)<br>
&emsp;6.6\. [step](#step)<br>
&emsp;6.7\. [upper_value](#upper_value)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [_values_changed](#_values_changed)<br>
&emsp;7.2\. [ratio_from_value](#ratio_from_value)<br>
&emsp;7.3\. [ratio_to_value](#ratio_to_value)<br>
&emsp;7.4\. [set_values](#set_values)<br>
&emsp;7.5\. [set_values_no_signal](#set_values_no_signal)<br>
8\. [Decisions](#decisions)<br>
&emsp;8.1\. [Why is it not a Range?](#why-is-it-not-a-range)<br>
&emsp;8.2\. [Why lower and upper, not left and right or min and max?](#why-lower-and-upper-not-left-and-right-or-min-and-max)<br>
&emsp;8.3\. [What happens if code sets the lower value above the upper one?](#what-happens-if-code-sets-the-lower-value-above-the-upper-one)<br>
&emsp;8.4\. [Why does the order not matter before the scene tree?](#why-does-the-order-not-matter-before-the-scene-tree)<br>
&emsp;8.5\. [Does undo in the inspector bring both values back?](#does-undo-in-the-inspector-bring-both-values-back)<br>
&emsp;8.6\. [Why do changes by code emit the signals?](#why-do-changes-by-code-emit-the-signals)<br>
&emsp;8.7\. [Why can the end always be reached?](#why-can-the-end-always-be-reached)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** keeps two values in order inside one range, rounds them to steps, and tells when they change.
- **Does not:** draw anything or react to the player (that is [RangeSlider](Class-RangeSlider), or your own control), or hold a single value (that is [Range](https://docs.godotengine.org/en/stable/classes/class_range.html)).
- **Used by:** [HRangeSlider](Class-HRangeSlider), [VRangeSlider](Class-VRangeSlider) and the user's own controls.
- **Data model:** [#1322](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1322), `Interval`

## Description

`Interval` is for two values what `Range` is for one. For a finished slider, take [HRangeSlider](Class-HRangeSlider) or [VRangeSlider](Class-VRangeSlider). For a control of your own, such as a bar that shows the damage of a weapon, extend `Interval` in GDScript or C#. Like `Range`, it is not offered in the dialog for new nodes. `Interval.new()` works in code, but shows nothing.

- **Order:** [min_value](#min_value) <= [lower_value](#lower_value) <= [upper_value](#upper_value) <= [max_value](#max_value) is always true.
- **Stop:** a value that is set stops at the other one. It never moves the other one along.
- **Range first:** once it is in the scene tree, set the range before the values, and set both values with [set_values](#set_values).
- **Before the scene tree:** until the control enters the scene tree for the first time, it remembers both values as you set them, and works them out again after each change. So a loaded scene has exactly the saved values, and you may set the two in any order. From then on, only the values you can read count.
- **Animation:** two tracks or two tweens for the two values stop at each other too. Let one `tween_method()` or one method track call `set_values()` instead.
- **Drawing:** each change of a value, the range or the scale draws the control again, so `_draw()` is enough to keep it up to date. [ratio_from_value](#ratio_from_value) says where a value belongs.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `bool` | [exp_edit](#exp_edit) = `false` |
| 0.4.0 | `float` | [lower_value](#lower_value) = `0.0` |
| 0.4.0 | `float` | [max_value](#max_value) = `100.0` |
| 0.4.0 | `float` | [min_distance](#min_distance) = `0.0` |
| 0.4.0 | `float` | [min_value](#min_value) = `0.0` |
| 0.4.0 | `float` | [step](#step) = `1.0` |
| 0.4.0 | `float` | [upper_value](#upper_value) = `100.0` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `void` | [_values_changed](#_values_changed)(lower: `float`, upper: `float`) virtual |
| 0.4.0 | `float` | [ratio_from_value](#ratio_from_value)(value: `float`) const |
| 0.4.0 | `float` | [ratio_to_value](#ratio_to_value)(ratio: `float`) const |
| 0.4.0 | `void` | [set_values](#set_values)(lower: `float`, upper: `float`) |
| 0.4.0 | `void` | [set_values_no_signal](#set_values_no_signal)(lower: `float`, upper: `float`) |

## Signals

The signals come only while the control is in the scene tree, as with `Range`. When something changes, both values are set first. Then come `lower_value_changed`, `upper_value_changed` and `values_changed`, in this order, each at most once and only if its value is a new one.

### lower_value_changed(value: `float`)

Emitted when [lower_value](#lower_value) has changed, by the player or by code. `value` is the new value.

### upper_value_changed(value: `float`)

Emitted when [upper_value](#upper_value) has changed, by the player or by code. `value` is the new value.

### values_changed(lower: `float`, upper: `float`)

Emitted once when at least one of the two values has changed, by the player or by code. `lower` and `upper` are the values now.

## Property Descriptions

### exp_edit
`bool` **exp_edit** = `false`
- `void set_exp_edit(enabled: bool)`
- `bool is_exp_edit()`

If `true`, small values get more room. From 0 to 100,000, the middle is 316 and three quarters are 5,623. The curve is that of `Range.exp_edit`. Two things are better here: the start is exactly 0 if `min_value` is 0, and a range such as 0 to 1 works.

With a `min_value` of 0, the curve starts at one [step](#step), or at a thousandth of `max_value` if `step` is 0. If `step` is as large as `max_value`, the scale is even. On invalid input: with a `min_value` below 0 the scale is even, and the scene dock shows a warning.

### lower_value
`float` **lower_value** = `0.0`
- `void set_lower_value(value: float)`
- `float get_lower_value()`

The smaller of the two values. Set by code, it stops at `upper_value`, or at [min_distance](#min_distance) before it, just as a handle does. `upper_value` never moves along. To move both, use [set_values](#set_values).

Until the control is in the scene tree for the first time, the order in which you set the two values does not matter, see [Description](#description). On invalid input: a number outside of the range goes to its nearer end, without an error. `NAN` gives an error in the console and changes nothing.

### max_value
`float` **max_value** = `100.0`
- `void set_max_value(maximum: float)`
- `float get_max_value()`

The end of the whole range. Both values stay inside: what is above it moves down to it, with the signals. If the range grows, the values stay where they are, rounded to [step](#step). On invalid input: a number below `min_value` gives `min_value`, without an error, as in `Range`. `NAN` and infinite numbers give an error in the console and change nothing.

### min_distance
`float` **min_distance** = `0.0`
- `void set_min_distance(distance: float)`
- `float get_min_distance()`

The smallest difference between the two values. A value that is set or dragged stops that far from the other one. If the values are already closer when you change it, `upper_value` moves up, and at the end of the range `lower_value` moves down. If it does not fit to `step`, the next larger step counts. On invalid input: a negative number counts as 0. If it is larger than the whole range, both values stay at the ends. `NAN` gives an error in the console and changes nothing.

### min_value
`float` **min_value** = `0.0`
- `void set_min_value(minimum: float)`
- `float get_min_value()`

The start of the whole range. Both values stay inside: what is below it moves up to it, with the signals. The steps count from here, so both values are rounded again. On invalid input: a number above `max_value` also raises `max_value` to it, without an error, as in `Range`. `NAN` and infinite numbers give an error in the console and change nothing.

### step
`float` **step** = `1.0`
- `void set_step(step: float)`
- `float get_step()`

Both values are rounded to `min_value` plus a multiple of `step`. `max_value` is always possible too, even if the steps do not fit: from 0 to 100 in steps of 30, the values are 0, 30, 60, 90 and 100. `0` means no rounding. A new `step` rounds both values at once. `Range` waits for the next change, but then a loaded scene could differ from the saved one. On invalid input: a negative number counts as 0. `NAN` and infinite numbers give an error in the console and change nothing.

### upper_value
`float` **upper_value** = `100.0`
- `void set_upper_value(value: float)`
- `float get_upper_value()`

The larger of the two values. Set by code, it stops at `lower_value`, or at [min_distance](#min_distance) after it. `lower_value` never moves along. On invalid input: as for [lower_value](#lower_value).

## Method Descriptions

### _values_changed
`void` **_values_changed**(lower: `float`, upper: `float`) virtual

Called in your own control when at least one of the two values has changed, just before the signals, and also after `set_values_no_signal()`. Like the signals, it comes only while the control is in the scene tree. You do not need it for drawing. No input is invalid.

### ratio_from_value
`float` **ratio_from_value**(value: `float`) const

Returns where `value` is in the range, from `0.0` at `min_value` to `1.0` at `max_value`, with the curve of [exp_edit](#exp_edit). It counts in values and does not know about languages written from right to left: there, use `1.0 - ratio`. On invalid input: a number outside of the range counts as its nearer end. If the range has no length, it returns `0.0`. `NAN` gives an error in the console and returns `0.0`.

### ratio_to_value
`float` **ratio_to_value**(ratio: `float`) const

Returns the value at `ratio`, from `0.0` to `1.0`, rounded to [step](#step). Use it to turn a place under the pointer into a value. On invalid input: a number outside of 0 to 1 counts as the nearer end. `NAN` gives an error in the console and returns `min_value`.

### set_values
`void` **set_values**(lower: `float`, upper: `float`)

Sets both values at once, so neither stops at the old value of the other. `values_changed` comes once, and no other code ever sees a mix of old and new values. Both are rounded to `step` and moved into the range. If they are closer than [min_distance](#min_distance), `upper_value` moves up, and at the end of the range `lower_value` moves down. On invalid input: `lower` above `upper`, or `NAN`, gives an error in the console and changes nothing.

### set_values_no_signal
`void` **set_values_no_signal**(lower: `float`, upper: `float`)

Like [set_values](#set_values), but without any signal. The control is drawn again. On invalid input: as for `set_values`.

## Decisions

### Why is it not a Range?

`Range` has one `value`, a `page` and `share()`. With two values they would be there without a meaning, and a connected `SpinBox` would change something nobody sees.

### Why lower and upper, not left and right or min and max?

`min_value` and `max_value` already mean the whole range in `Range`. Left and right are wrong when the slider stands or is mirrored.

```gdscript
slider.max_value = 100000
slider.upper_value = 25000
```

### What happens if code sets the lower value above the upper one?

It stops there, as a handle does. `set_values()` with a wrong order is a mistake in the code and gives an error instead.

```gdscript
slider.set_values(1000, 25000)
slider.lower_value = 30000     # 25000 to 25000
slider.set_values(5000, 10)    # error, still 25000 to 25000
```

### Why does the order not matter before the scene tree?

A scene file sets one property after the other. It sets 1,000 while the upper value is still 100, and 1,000 would be lost. `TabBar` also remembers its tab until it is ready.

```gdscript
var slider := HRangeSlider.new()
slider.max_value = 100000
slider.lower_value = 1000      # 100 for now, the upper value is still 100
slider.upper_value = 25000     # 1000 to 25000
add_child(slider)
```

### Does undo in the inspector bring both values back?

Yes, with one step. If a smaller `max_value` has moved both values, undo restores them together, so neither stops at the other.

### Why do changes by code emit the signals?

`HSlider` does it, and this control stands next to it in the same menu. Use `set_values_no_signal()` to stay silent.

### Why can the end always be reached?

In `Range`, 0 to 100 in steps of 30 ends at 90. In a filter the player must be able to say "no upper limit".

## Example
**GDScript**

```gdscript
# damage_bar.gd
class_name DamageBar
extends Interval

func _draw() -> void:
	var start := ratio_from_value(lower_value) * size.x
	var end := ratio_from_value(upper_value) * size.x
	draw_rect(Rect2(Vector2.ZERO, size), Color.DIM_GRAY)
	draw_rect(Rect2(start, 0, end - start, size.y), Color.ORANGE)
```

**C#**

```csharp
// DamageBar.cs
using Godot;

[GlobalClass]
public partial class DamageBar : Interval
{
    public override void _Draw()
    {
        float start = (float)RatioFromValue(value: LowerValue) * Size.X;
        float end = (float)RatioFromValue(value: UpperValue) * Size.X;
        DrawRect(rect: new Rect2(position: Vector2.Zero, size: Size), color: Colors.DimGray);
        DrawRect(rect: new Rect2(x: start, y: 0, width: end - start, height: Size.Y), color: Colors.Orange);
    }
}
```

## Guides

- [Range-Sliders](Range-Sliders), step 10

