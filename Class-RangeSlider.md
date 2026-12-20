# RangeSlider

> **Status:** 🟡 Planned · Contract: [#1323](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1323) · Version: 0.4.0

**Inherits:** [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

**Inherited By:** [HRangeSlider](Class-HRangeSlider), [VRangeSlider](Class-VRangeSlider)

Abstract base class for sliders with two handles, which pick a lower and an upper value inside one range.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Tutorials](#tutorials)<br>
4\. [Properties](#properties)<br>
5\. [Methods](#methods)<br>
6\. [Signals](#signals)<br>
&emsp;6.1\. [drag_ended(value_changed: `bool`)](#drag_endedvalue_changed-bool)<br>
&emsp;6.2\. [drag_started()](#drag_started)<br>
&emsp;6.3\. [lower_value_changed(value: `float`)](#lower_value_changedvalue-float)<br>
&emsp;6.4\. [upper_value_changed(value: `float`)](#upper_value_changedvalue-float)<br>
&emsp;6.5\. [values_changed(lower: `float`, upper: `float`)](#values_changedlower-float-upper-float)<br>
7\. [Theme Properties](#theme-properties)<br>
8\. [Property Descriptions](#property-descriptions)<br>
&emsp;8.1\. [custom_arrow_step](#custom_arrow_step)<br>
&emsp;8.2\. [editable](#editable)<br>
&emsp;8.3\. [exp_edit](#exp_edit)<br>
&emsp;8.4\. [lower_value](#lower_value)<br>
&emsp;8.5\. [max_value](#max_value)<br>
&emsp;8.6\. [min_distance](#min_distance)<br>
&emsp;8.7\. [min_value](#min_value)<br>
&emsp;8.8\. [scrollable](#scrollable)<br>
&emsp;8.9\. [step](#step)<br>
&emsp;8.10\. [tick_count](#tick_count)<br>
&emsp;8.11\. [ticks_on_borders](#ticks_on_borders)<br>
&emsp;8.12\. [ticks_position](#ticks_position)<br>
&emsp;8.13\. [upper_value](#upper_value)<br>
9\. [Method Descriptions](#method-descriptions)<br>
&emsp;9.1\. [is_dragging](#is_dragging)<br>
&emsp;9.2\. [set_values](#set_values)<br>
&emsp;9.3\. [set_values_no_signal](#set_values_no_signal)<br>
10\. [Decisions](#decisions)<br>
&emsp;10.1\. [Why is it not a Range or a Slider?](#why-is-it-not-a-range-or-a-slider)<br>
&emsp;10.2\. [Why lower and upper, not left and right or min and max?](#why-lower-and-upper-not-left-and-right-or-min-and-max)<br>
&emsp;10.3\. [What happens if code sets the lower value above the upper one?](#what-happens-if-code-sets-the-lower-value-above-the-upper-one)<br>
&emsp;10.4\. [Why do changes by code emit the signals?](#why-do-changes-by-code-emit-the-signals)<br>
&emsp;10.5\. [Why can the end always be reached?](#why-can-the-end-always-be-reached)<br>
&emsp;10.6\. [Why does a click between the handles change nothing?](#why-does-a-click-between-the-handles-change-nothing)
<!-- /toc -->

## Responsibility

- **Does:** holds two values in order inside one range, and lets a player change them.
- **Does not:** hold a single value (that is [HSlider](https://docs.godotengine.org/en/stable/classes/class_hslider.html)), let a player type a number (that is [SpinBox](https://docs.godotengine.org/en/stable/classes/class_spinbox.html)), show the numbers (that is `Label`) or filter anything (that is your script).
- **Used by:** shop filters, level and time spans in game menus, the user's scripts.
- **Data model:** [#1322](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1322), `RangeSlider`

## Description

Put an [HRangeSlider](Class-HRangeSlider) or a [VRangeSlider](Class-VRangeSlider) into your scene. `RangeSlider` itself is abstract. The whole range goes from [min_value](#min_value) to [max_value](#max_value), the two handles are [lower_value](#lower_value) and [upper_value](#upper_value). It is not a `Range`, so it has no `value`, `ratio` or `share()`.

![Sketch of all states of the slider: normal, pointer, dragging, focus on each handle, locked, both handles on one spot, ticks](images/Range-Sliders/handle-states.png)

- **Order:** `min_value` <= `lower_value` <= `upper_value` <= `max_value` is always true. A dragged handle stops at the other one, it never pushes or swaps.
- **Press:** a handle comes first. If the areas of both handles cover the pointer, the nearer one is taken. The part between the areas moves both handles, and their distance in values stays. A press on the empty track brings the nearest handle there and drags it on. The pressed handle gets the focus.
- **One spot:** while the handles overlap on the screen, the first movement of 4 pixels decides. Towards smaller values it takes the lower handle, towards larger values the upper one. This counts in values, so it is also right when the slider stands or is mirrored. At an end only one direction is possible, so the player is never stuck.
- **Keys:** the arrows along the slider move the handle with the focus. Shift and an arrow moves both. Home and End go as far as the handle can: to the end of the range, or to the other handle.
- **Tab:** goes to the lower handle, the upper handle, then the next control. Shift+Tab goes the same way back. Enter, Space or A on a gamepad switch the handle. The arrows across the slider leave it. `focus_mode` is `FOCUS_ALL` from the start, as in `Slider`.
- **Wheel:** moves the handle nearest to the pointer, see [scrollable](#scrollable).
- **Touch:** one finger drags. A second finger is ignored. Make the handles larger with the theme constant `grab_area_size`.
- **Right to left:** an `HRangeSlider` is mirrored, the lower handle is on the right. The arrow keys move the handle the way they point.
- **Screen reader:** each handle is a slider of its own, "Lower value" and "Upper value", with its value and its limits. Both names go through the translations of the game.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

**GDScript**
```gdscript
func _ready() -> void:
	var slider := HRangeSlider.new()
	slider.max_value = 100000
	slider.set_values(1000, 25000)
	slider.values_changed.connect(_on_slider_values_changed)
	add_child(slider)

func _on_slider_values_changed(lower: float, upper: float) -> void:
	print(lower, " to ", upper)
```

**C#**
```csharp
public override void _Ready()
{
    var slider = new HRangeSlider();
    slider.MaxValue = 100000;
    slider.SetValues(lower: 1000, upper: 25000);
    slider.ValuesChanged += OnSliderValuesChanged;
    AddChild(node: slider);
}

private void OnSliderValuesChanged(double lower, double upper)
{
    GD.Print($"{lower} to {upper}");
}
```

## Tutorials

- [Range-Sliders](Range-Sliders)

## Properties

| Type | Name | Default |
|---|---|---|
| `float` | [custom_arrow_step](#custom_arrow_step) | `0.0` |
| `bool` | [editable](#editable) | `true` |
| `bool` | [exp_edit](#exp_edit) | `false` |
| `float` | [lower_value](#lower_value) | `0.0` |
| `float` | [max_value](#max_value) | `100.0` |
| `float` | [min_distance](#min_distance) | `0.0` |
| `float` | [min_value](#min_value) | `0.0` |
| `bool` | [scrollable](#scrollable) | `true` |
| `float` | [step](#step) | `1.0` |
| `int` | [tick_count](#tick_count) | `0` |
| `bool` | [ticks_on_borders](#ticks_on_borders) | `false` |
| `Slider.TickPosition` | [ticks_position](#ticks_position) | `0` |
| `float` | [upper_value](#upper_value) | `100.0` |

## Methods

| Return | Signature |
|---|---|
| `bool` | [is_dragging](#is_dragging)() const |
| `void` | [set_values](#set_values)(lower: `float`, upper: `float`) |
| `void` | [set_values_no_signal](#set_values_no_signal)(lower: `float`, upper: `float`) |

## Signals

The signals come only while the slider is in the scene tree, as with `Range`. When something changes, both values are set first. Then come `lower_value_changed`, `upper_value_changed` and `values_changed`, in this order, each at most once and only if its value is a new one.

### drag_ended(value_changed: `bool`)

Emitted when the player lets go. `value_changed` is `true` if one of the values is different from the start of the drag. Every `drag_started` is followed by it, also if the slider is hidden, locked or removed from the scene during the drag. Not emitted for keys and the wheel.

### drag_started()

Emitted when the player presses a handle, the part between them or the track, before any value changes. Not emitted for keys and the wheel.

### lower_value_changed(value: `float`)

Emitted when [lower_value](#lower_value) has changed, by the player or by code. `value` is the new value.

### upper_value_changed(value: `float`)

Emitted when [upper_value](#upper_value) has changed, by the player or by code. `value` is the new value.

### values_changed(lower: `float`, upper: `float`)

Emitted once when at least one of the two values has changed, by the player or by code. While the player drags, it comes with every step of a handle. `lower` and `upper` are the values now.

## Theme Properties

| Type | Name | Default | Description |
|---|---|---|---|
| `int` | center_grabber | `0` | As in `Slider`: with `1`, the middle of a handle reaches the end of the track. |
| `int` | grab_area_size | `24` | Width and height in pixels of the area in which a press takes a handle, at least as large as its icon. The slider is at least that high, or that wide when it stands. Use 44 for touch. A negative number counts as 0. |
| `int` | grabber_max_size | `0` | As in `Slider`: largest size of a handle, `0` means no limit. |
| `int` | grabber_offset | `0` | As in `Slider`: moves the handles across the track. |
| `int` | tick_max_size | `0` | As in `Slider`: largest size of a tick, `0` means no limit. |
| `int` | tick_offset | `0` | As in `Slider`: moves the ticks across the track. |
| `Texture2D` | grabber | | A handle. |
| `Texture2D` | grabber_disabled | | A handle when `editable` is `false`. |
| `Texture2D` | grabber_highlight | | The handle under the pointer, dragged or with the focus. |
| `Texture2D` | tick | | A tick. |
| `AudioStream` | drag_ended_sound, drag_started_sound, focus_sound, value_change_rejected_sound, value_changed_sound | | As in `Slider`. |
| `StyleBox` | focus | | The frame around the handle that the keys move. Not in `Slider`. |
| `StyleBox` | grabber_area | | The part between the handles. |
| `StyleBox` | grabber_area_highlight | | The part between the handles, under the pointer or dragged. |
| `StyleBox` | slider | | The track. |

If no theme has an item for `HRangeSlider`, the one of `HSlider` is used, and for `VRangeSlider` the one of `VSlider`. So the slider fits a game that has styled only its normal sliders. `focus` and `grab_area_size` have their own defaults.

## Property Descriptions

### custom_arrow_step
`float` **custom_arrow_step** = `0.0`
- `void set_custom_arrow_step(step: float)`
- `float get_custom_arrow_step()`

How far one press of an arrow key, one step of a held gamepad direction or one notch of the wheel moves a handle. A handle always moves by whole [steps](#step), rounded up, at least one. `0` means one hundredth of the slider: from 0 to 100,000 that is 1,000, and 100 presses cross any range. With [exp_edit](#exp_edit) it is one hundredth of the way on the screen. For exact control, set it to the same number as `step`. On invalid input: a negative number counts as 0.

### editable
`bool` **editable** = `true`
- `void set_editable(editable: bool)`
- `bool is_editable()`

If `false`, the player cannot change anything and the handles are pale. Code still can. Setting it to `false` during a drag ends the drag. No input is invalid.

### exp_edit
`bool` **exp_edit** = `false`
- `void set_exp_edit(enabled: bool)`
- `bool is_exp_edit()`

If `true`, small values get more room. From 0 to 100,000, the middle of the slider is 316 and three quarters are 5,623. The curve is that of `Range.exp_edit`. Two things are better here: the left end is exactly 0 if `min_value` is 0, and a range such as 0 to 1 works.

With a `min_value` of 0, the curve starts at one [step](#step), or at a thousandth of `max_value` if `step` is 0. If `step` is as large as `max_value`, the scale is even. On invalid input: with a `min_value` below 0 the scale is even, and the scene dock shows a warning.

### lower_value
`float` **lower_value** = `0.0`
- `void set_lower_value(value: float)`
- `float get_lower_value()`

The value of the lower handle: left, on the right in languages written from right to left, at the bottom when the slider stands. Set by code, it counts: if it is above `upper_value`, or closer than [min_distance](#min_distance), `upper_value` moves up with it. On invalid input: a number outside of the range goes to its nearer end, without an error. `NAN` gives an error in the console and changes nothing.

### max_value
`float` **max_value** = `100.0`
- `void set_max_value(maximum: float)`
- `float get_max_value()`

The end of the whole range. Both values stay inside: what is above it moves down to it, with the signals. If the range grows, the handles keep their values. On invalid input: a number below `min_value` gives `min_value`, without an error, as in `Range`. `NAN` and infinite numbers give an error in the console and change nothing.

### min_distance
`float` **min_distance** = `0.0`
- `void set_min_distance(distance: float)`
- `float get_min_distance()`

The smallest difference between the two values. A dragged handle stops that far from the other one. If the values are closer when you set it, `upper_value` moves up, and at the end of the range `lower_value` moves down. If it does not fit to `step`, the next larger step counts. On invalid input: a negative number counts as 0. If it is larger than the whole range, both handles stay at the ends. `NAN` gives an error in the console and changes nothing.

### min_value
`float` **min_value** = `0.0`
- `void set_min_value(minimum: float)`
- `float get_min_value()`

The start of the whole range. Both values stay inside: what is below it moves up to it, with the signals. On invalid input: a number above `max_value` also raises `max_value` to it, without an error, as in `Range`. `NAN` and infinite numbers give an error in the console and change nothing.

### scrollable
`bool` **scrollable** = `true`
- `void set_scrollable(scrollable: bool)`
- `bool is_scrollable()`

If `true`, the wheel moves the handle nearest to the pointer. Switch it off inside a `ScrollContainer`, so the wheel scrolls the page. No input is invalid.

### step
`float` **step** = `1.0`
- `void set_step(step: float)`
- `float get_step()`

Both values are rounded to `min_value` plus a multiple of `step`. `max_value` is always possible too, even if the steps do not fit: from 0 to 100 in steps of 30, the values are 0, 30, 60, 90 and 100. `0` means no rounding. A new `step` counts from the next change on, as in `Range`. On invalid input: a negative number counts as 0.

### tick_count
`int` **tick_count** = `0`
- `void set_tick_count(count: int)`
- `int get_tick_count()`

Number of ticks, evenly spread along the slider, including the two at the ends. With [exp_edit](#exp_edit), the values between two ticks are therefore not equally large. On invalid input: below 2, no tick is shown.

### ticks_on_borders
`bool` **ticks_on_borders** = `false`
- `void set_ticks_on_borders(enabled: bool)`
- `bool get_ticks_on_borders()`

If `true`, the first and the last tick are shown too. No input is invalid.

### ticks_position
`Slider.TickPosition` **ticks_position** = `0`
- `void set_ticks_position(position: Slider.TickPosition)`
- `Slider.TickPosition get_ticks_position()`

On which side the ticks are: bottom or right, top or left, both, or in the center. On invalid input: a number outside of the enumeration gives an error in the console and changes nothing.

### upper_value
`float` **upper_value** = `100.0`
- `void set_upper_value(value: float)`
- `float get_upper_value()`

The value of the upper handle. Set by code, it counts: if it is below `lower_value`, or closer than [min_distance](#min_distance), `lower_value` moves down with it. On invalid input: as for [lower_value](#lower_value).

## Method Descriptions

### is_dragging
`bool` **is_dragging**() const

Returns `true` from `drag_started` until just before `drag_ended`. Use it in `values_changed` to tell a drag from a key press, the wheel or code. No input is invalid.

### set_values
`void` **set_values**(lower: `float`, upper: `float`)

Sets both values at once. `values_changed` comes once, and no other code ever sees a mix of old and new values. Both are rounded to `step` and moved into the range. If they are closer than [min_distance](#min_distance), `upper_value` moves up, and at the end of the range `lower_value` moves down. On invalid input: `lower` above `upper`, or `NAN`, gives an error in the console and changes nothing.

### set_values_no_signal
`void` **set_values_no_signal**(lower: `float`, upper: `float`)

Like [set_values](#set_values), but without any signal. The slider is drawn again. On invalid input: as for `set_values`.

## Decisions

### Why is it not a Range or a Slider?

`Range` has one `value`, a `page` and `share()`. With two handles they would be there without a meaning, and a connected `SpinBox` would change something nobody sees.

### Why lower and upper, not left and right or min and max?

`min_value` and `max_value` already mean the whole range in `Range`. Left and right are wrong when the slider stands or is mirrored.

```gdscript
slider.max_value = 100000
slider.upper_value = 25000
```

### What happens if code sets the lower value above the upper one?

The value just set counts, and the other moves along. `set_values()` with a wrong order is a mistake in the code and gives an error instead.

```gdscript
slider.set_values(1000, 25000)
slider.lower_value = 30000     # 30000 to 30000
slider.set_values(5000, 10)    # error, still 30000 to 30000
```

### Why do changes by code emit the signals?

`HSlider` does it, and this control stands next to it in the same menu. Use `set_values_no_signal()` to stay silent.

### Why can the end always be reached?

In `Range`, 0 to 100 in steps of 30 ends at 90. In a filter the player must be able to say "no upper limit".

### Why does a click between the handles change nothing?

It starts moving the span. If a handle jumped there, a player who only wants to move the span would lose it.
