# ProgressBarStyle

> [!IMPORTANT]
> **CREATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **LAST UPDATED IN:** [0.1.0](Whats-New-0.1.0)<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#285](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/285)

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html) < [RefCounted](https://docs.godotengine.org/en/stable/classes/class_refcounted.html) < [Object](https://docs.godotengine.org/en/stable/classes/class_object.html)

The shared look of world-space bars drawn by [ProgressBarServer](Class-ProgressBarServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Properties](#properties)<br>
3\. [Enumerations](#enumerations)<br>
&emsp;3.1\. [enum FollowMode](#enum-followmode)<br>
4\. [Property Descriptions](#property-descriptions)<br>
&emsp;4.1\. [background](#background)<br>
&emsp;4.2\. [fill](#fill)<br>
&emsp;4.3\. [fill_mode](#fill_mode)<br>
&emsp;4.4\. [follow_mode](#follow_mode)<br>
&emsp;4.5\. [hide_when_empty](#hide_when_empty)<br>
&emsp;4.6\. [hide_when_full](#hide_when_full)<br>
&emsp;4.7\. [offset](#offset)<br>
&emsp;4.8\. [size](#size)<br>
5\. [Example](#example)<br>
6\. [Guides](#guides)
<!-- /toc -->

## Description


Describes size, position, [StyleBox](https://docs.godotengine.org/en/stable/classes/class_stylebox.html)es, fill direction and follow behavior of bars created with [`ProgressBarServer.bar_create()`](Class-ProgressBarServer#bar_create). Many bars share one style; changing the style (or one of its [StyleBox](https://docs.godotengine.org/en/stable/classes/class_stylebox.html)es) emits `Resource.changed` and redraws every bar that uses it.

Save a style as a `.tres` file to edit it in the Inspector and share it between unit types.

**C++ (GDExtension)**
```cpp
Ref<ProgressBarStyle> style;
style.instantiate();
style->set_size(Vector2(40, 5));
style->set_offset(Vector2(0, -32));
Ref<StyleBoxFlat> fill;
fill.instantiate();
fill->set_bg_color(Color(0, 1, 0));
style->set_fill(fill);
style->set_follow_mode(ProgressBarStyle::FOLLOW_MODE_POSITION_ONLY);
```

## Properties


| Version | Type | Name | Default |
|---|---|---|---|
| 0.1.0 | `StyleBox` | [background](#background) |  |
| 0.1.0 | `StyleBox` | [fill](#fill) |  |
| 0.1.0 | `ProgressBar.FillMode` | [fill_mode](#fill_mode) | `0` |
| 0.1.0 | `FollowMode` | [follow_mode](#follow_mode) | `0` |
| 0.1.0 | `bool` | [hide_when_empty](#hide_when_empty) | `false` |
| 0.1.0 | `bool` | [hide_when_full](#hide_when_full) | `false` |
| 0.1.0 | `Vector2` | [offset](#offset) | `Vector2(0, -20)` |
| 0.1.0 | `Vector2` | [size](#size) | `Vector2(32, 4)` |

## Enumerations


### enum FollowMode

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.1.0 | `FOLLOW_MODE_INHERIT` | 0 | The bar inherits the full transform of its parent: it moves, rotates and scales with the unit. This costs nothing per frame. |
| 0.1.0 | `FOLLOW_MODE_POSITION_ONLY` | 1 | The bar follows only the position of its parent and stays upright and unscaled when the unit rotates or scales. The server updates these bars once per frame. |
| 0.1.0 | `FOLLOW_MODE_MAX` | 2 | Represents the size of the `FollowMode` enum. |

## Property Descriptions


### background
`StyleBox` **background**
- `void set_background(value: StyleBox)`
- `StyleBox get_background()`

The [StyleBox](https://docs.godotengine.org/en/stable/classes/class_stylebox.html) drawn behind the fill, over the whole bar. If `null`, the `background` theme item of [ProgressBar](https://docs.godotengine.org/en/stable/classes/class_progressbar.html) is used (project theme first, then the default theme).

### fill
`StyleBox` **fill**
- `void set_fill(value: StyleBox)`
- `StyleBox get_fill()`

The [StyleBox](https://docs.godotengine.org/en/stable/classes/class_stylebox.html) drawn for the filled part. Like [ProgressBar](https://docs.godotengine.org/en/stable/classes/class_progressbar.html), the fill keeps the minimum size of this [StyleBox](https://docs.godotengine.org/en/stable/classes/class_stylebox.html) and is not drawn at ratio `0.0`. If `null`, the `fill` theme item of [ProgressBar](https://docs.godotengine.org/en/stable/classes/class_progressbar.html) is used.

### fill_mode
`ProgressBar.FillMode` **fill_mode** = `0`
- `void set_fill_mode(value: ProgressBar.FillMode)`
- `ProgressBar.FillMode get_fill_mode()`

The direction in which the bar fills, see `ProgressBar.FillMode`. There is no right-to-left mirroring in world space.

### follow_mode
`FollowMode` **follow_mode** = `0`
- `void set_follow_mode(value: FollowMode)`
- `FollowMode get_follow_mode()`

How the bar follows its parent's transform.

### hide_when_empty
`bool` **hide_when_empty** = `false`
- `void set_hide_when_empty(value: bool)`
- `bool is_hide_when_empty()`

If `true`, bars with ratio `0.0` are hidden.

### hide_when_full
`bool` **hide_when_full** = `false`
- `void set_hide_when_full(value: bool)`
- `bool is_hide_when_full()`

If `true`, bars with ratio `1.0` are hidden, for example health bars of unhurt units.

### offset
`Vector2` **offset** = `Vector2(0, -20)`
- `void set_offset(value: Vector2)`
- `Vector2 get_offset()`

The center of the bar in the parent's local space (for example above the unit). It is added to the offset set with [`ProgressBarServer.bar_set_offset()`](Class-ProgressBarServer#bar_set_offset).

### size
`Vector2` **size** = `Vector2(32, 4)`
- `void set_size(value: Vector2)`
- `Vector2 get_size()`

The size of the bar in pixels, in the parent's local space.

## Example

**GDScript**
```gdscript
var style = ProgressBarStyle.new()
style.size = Vector2(40, 5)
style.offset = Vector2(0, -32)
var fill = StyleBoxFlat.new()
fill.bg_color = Color.GREEN
style.fill = fill
style.follow_mode = ProgressBarStyle.FOLLOW_MODE_POSITION_ONLY
```

**C#**
```csharp
var style = new ProgressBarStyle();
style.Size = new Vector2(40, 5);
style.Offset = new Vector2(0, -32);
var fill = new StyleBoxFlat();
fill.BgColor = Colors.Green;
style.Fill = fill;
style.FollowMode = ProgressBarStyle.FollowModeEnum.PositionOnly;
```

## Guides

- [Guide: World-Space Progress Bars](World-Space-Progress-Bars)
