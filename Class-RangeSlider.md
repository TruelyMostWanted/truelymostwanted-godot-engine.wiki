# RangeSlider

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#1316](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1316)

**Inherits:** [Interval](Class-Interval) < [Control](https://docs.godotengine.org/en/stable/classes/class_control.html)

**Inherited By:** [HRangeSlider](Class-HRangeSlider), [VRangeSlider](Class-VRangeSlider)

Abstract base class for sliders with two handles, with which a player picks a lower and an upper value inside one range.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Signals](#signals)<br>
&emsp;5.1\. [drag_ended(value_changed: `bool`)](#drag_endedvalue_changed-bool)<br>
&emsp;5.2\. [drag_started()](#drag_started)<br>
6\. [Theme Properties](#theme-properties)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [custom_arrow_step](#custom_arrow_step)<br>
&emsp;7.2\. [editable](#editable)<br>
&emsp;7.3\. [scrollable](#scrollable)<br>
&emsp;7.4\. [tick_count](#tick_count)<br>
&emsp;7.5\. [ticks_on_borders](#ticks_on_borders)<br>
&emsp;7.6\. [ticks_position](#ticks_position)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [is_dragging](#is_dragging)<br>
9\. [Decisions](#decisions)<br>
&emsp;9.1\. [Why is the range on another page?](#why-is-the-range-on-another-page)<br>
&emsp;9.2\. [Why does a click between the handles change nothing?](#why-does-a-click-between-the-handles-change-nothing)<br>
10\. [Example](#example)<br>
11\. [Guides](#guides)
<!-- /toc -->

## Responsibility


- **Does:** draws the track, the handles and the ticks, and lets a player move them by mouse, touch, keys, gamepad and screen reader.
- **Does not:** keep the range and the two values in order (that is [Interval](Class-Interval)), hold a single value (that is [HSlider](https://docs.godotengine.org/en/stable/classes/class_hslider.html)), let a player type a number (that is [SpinBox](https://docs.godotengine.org/en/stable/classes/class_spinbox.html)), show the numbers (that is `Label`) or filter anything (that is your script).
- **Used by:** shop filters, level and time spans in game menus, the user's scripts.
- **Data model:** [#1322](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1322), `RangeSlider`

## Description


Put an [HRangeSlider](Class-HRangeSlider) or a [VRangeSlider](Class-VRangeSlider) into your scene. `RangeSlider` itself is abstract. The range, the two values and their signals come from [Interval](Class-Interval): the whole range goes from [min_value](Class-Interval#min_value) to [max_value](Class-Interval#max_value), the two handles are [lower_value](Class-Interval#lower_value) and [upper_value](Class-Interval#upper_value).

![Sketch of all states of the slider: normal, pointer, dragging, focus on each handle, locked, both handles on one spot, ticks](images/Range-Sliders/handle-states.png)

- **Order:** a handle stops at the other one, or at [min_distance](Class-Interval#min_distance) before it. It never pushes it and they never swap.
- **Press:** a handle comes first. If the areas of both handles cover the pointer, the nearer one is taken. The part between the areas moves both handles, and their distance in values stays. A press on the empty track brings the nearest handle there and drags it on. The pressed handle gets the focus.
- **One spot:** while the handles overlap on the screen, the first movement of 4 pixels decides. Towards smaller values it takes the lower handle, towards larger values the upper one. This counts in values, so it is also right when the slider stands or is mirrored. At an end only one direction is possible, so the player is never stuck.
- **Keys:** the arrows along the slider move the handle with the focus. Shift and an arrow moves both. Home and End go as far as the handle can: to the end of the range, or to the other handle.
- **Tab:** goes to the lower handle, the upper handle, then the next control. Shift+Tab goes the same way back. Enter, Space or A on a gamepad switch the handle. The arrows across the slider leave it. `focus_mode` is `FOCUS_ALL` from the start, as in `Slider`.
- **Wheel:** moves the handle nearest to the pointer, see [scrollable](#scrollable).
- **Touch:** one finger drags. A second finger is ignored. Make the handles larger with the theme constant `grab_area_size`.
- **Right to left:** an `HRangeSlider` is mirrored, the lower handle is on the right. The arrow keys move the handle the way they point.
- **Screen reader:** each handle is a slider of its own, "Lower value" and "Upper value", with its value and its limits. Both names go through the translations of the game.

Like every control in the scene tree, use it only on the main thread. From another thread, use `call_deferred()`. It works the same on all platforms and on the web.

## Properties


| Version | Type | Name |
|---|---|---|
| 0.4.0 | `float` | [custom_arrow_step](#custom_arrow_step) = `0.0` |
| 0.4.0 | `bool` | [editable](#editable) = `true` |
| 0.4.0 | `bool` | [scrollable](#scrollable) = `true` |
| 0.4.0 | `int` | [tick_count](#tick_count) = `0` |
| 0.4.0 | `bool` | [ticks_on_borders](#ticks_on_borders) = `false` |
| 0.4.0 | `Slider.TickPosition` | [ticks_position](#ticks_position) = `0` |

## Methods


| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `bool` | [is_dragging](#is_dragging)() const |

## Signals


The signals for changed values are on the page of [Interval](Class-Interval#signals). While the player drags, they come with every step of a handle.

### drag_ended(value_changed: `bool`)

Emitted when the player lets go. `value_changed` is `true` if one of the values is different from the start of the drag. Every `drag_started` is followed by it, also if the slider is hidden, locked or removed from the scene during the drag. Not emitted for keys and the wheel.

### drag_started()

Emitted when the player presses a handle, the part between them or the track, before any value changes. Not emitted for keys and the wheel.

## Theme Properties


| Version | Type | Name | Description |
|---|---|---|---|
| 0.4.0 | `int` | center_grabber = `0` | As in `Slider`: with `1`, the middle of a handle reaches the end of the track. |
| 0.4.0 | `int` | grab_area_size = `24` | Width and height in pixels of the area in which a press takes a handle, at least as large as its icon. The slider is at least that high, or that wide when it stands. Use 44 for touch. A negative number counts as 0. |
| 0.4.0 | `int` | grabber_max_size = `0` | As in `Slider`: largest size of a handle, `0` means no limit. |
| 0.4.0 | `int` | grabber_offset = `0` | As in `Slider`: moves the handles across the track. |
| 0.4.0 | `int` | tick_max_size = `0` | As in `Slider`: largest size of a tick, `0` means no limit. |
| 0.4.0 | `int` | tick_offset = `0` | As in `Slider`: moves the ticks across the track. |
| 0.4.0 | `Texture2D` | grabber | A handle. |
| 0.4.0 | `Texture2D` | grabber_disabled | A handle when `editable` is `false`. |
| 0.4.0 | `Texture2D` | grabber_highlight | The handle under the pointer, dragged or with the focus. |
| 0.4.0 | `Texture2D` | tick | A tick. |
| 0.4.0 | `AudioStream` | drag_ended_sound, drag_started_sound, focus_sound, value_change_rejected_sound, value_changed_sound | As in `Slider`. |
| 0.4.0 | `StyleBox` | focus | The frame around the handle that the keys move. Not in `Slider`. |
| 0.4.0 | `StyleBox` | grabber_area | The part between the handles. |
| 0.4.0 | `StyleBox` | grabber_area_highlight | The part between the handles, under the pointer or dragged. |
| 0.4.0 | `StyleBox` | slider | The track. |

If no theme has an item for `HRangeSlider`, the one of `HSlider` is used, and for `VRangeSlider` the one of `VSlider`. So the slider fits a game that has styled only its normal sliders. `focus` and `grab_area_size` have their own defaults.

## Property Descriptions


### custom_arrow_step
`float` **custom_arrow_step** = `0.0`
- `void set_custom_arrow_step(step: float)`
- `float get_custom_arrow_step()`

How far one press of an arrow key, one step of a held gamepad direction or one notch of the wheel moves a handle. A handle always moves by whole [steps](Class-Interval#step), rounded up, at least one. `0` means one hundredth of the slider: from 0 to 100,000 that is 1,000, and 100 presses cross any range. With [exp_edit](Class-Interval#exp_edit) it is one hundredth of the way on the screen. For exact control, set it to the same number as `step`. On invalid input: a negative number counts as 0.

### editable
`bool` **editable** = `true`
- `void set_editable(editable: bool)`
- `bool is_editable()`

If `false`, the player cannot change anything and the handles are pale. Code still can. Setting it to `false` during a drag ends the drag. No input is invalid.

### scrollable
`bool` **scrollable** = `true`
- `void set_scrollable(scrollable: bool)`
- `bool is_scrollable()`

If `true`, the wheel moves the handle nearest to the pointer. Switch it off inside a `ScrollContainer`, so the wheel scrolls the page. No input is invalid.

### tick_count
`int` **tick_count** = `0`
- `void set_tick_count(count: int)`
- `int get_tick_count()`

Number of ticks, evenly spread along the slider, including the two at the ends. With [exp_edit](Class-Interval#exp_edit), the values between two ticks are therefore not equally large. On invalid input: below 2, no tick is shown.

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

## Method Descriptions


### is_dragging
`bool` **is_dragging**() const

Returns `true` from `drag_started` until just before `drag_ended`. Use it in `values_changed` to tell a drag from a key press, the wheel or code. No input is invalid.

## Decisions


### Why is the range on another page?

`Interval` is to `RangeSlider` what `Range` is to `Slider`. The values can then be used by other controls too, not only by a slider.

### Why does a click between the handles change nothing?

It starts moving the span. If a handle jumped there, a player who only wants to move the span would lose it.

## Example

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

## Guides

- [Range-Sliders](Range-Sliders)
