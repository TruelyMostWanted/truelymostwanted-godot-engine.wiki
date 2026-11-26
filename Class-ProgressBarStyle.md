# ProgressBarStyle

**Inherits:** [Resource](https://docs.godotengine.org/en/stable/classes/class_resource.html)

The shared look of world-space bars drawn by [ProgressBarServer](Class-ProgressBarServer).

<!-- toc -->
**Contents**

1\. [Description](#description)<br>
2\. [Tutorials](#tutorials)<br>
3\. [Properties](#properties)<br>
4\. [Enumerations](#enumerations)<br>
&emsp;4.1\. [enum FollowMode](#enum-followmode)<br>
5\. [Property Descriptions](#property-descriptions)<br>
&emsp;5.1\. [background](#background)<br>
&emsp;5.2\. [fill](#fill)<br>
&emsp;5.3\. [fill_mode](#fill_mode)<br>
&emsp;5.4\. [follow_mode](#follow_mode)<br>
&emsp;5.5\. [hide_when_empty](#hide_when_empty)<br>
&emsp;5.6\. [hide_when_full](#hide_when_full)<br>
&emsp;5.7\. [offset](#offset)<br>
&emsp;5.8\. [size](#size)
<!-- /toc -->

## Description

Describes size, position, `StyleBox`es, fill direction and follow behavior of bars created with `ProgressBarServer.bar_create()`. Many bars share one style; changing the style (or one of its `StyleBox`es) emits `changed` and redraws every bar that uses it.

Save a style as a `.tres` file to edit it in the Inspector and share it between unit types.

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

## Tutorials

- [Guide: World-Space Progress Bars](World-Space-Progress-Bars)

## Properties

| Type | Name | Default |
|---|---|---|
| `StyleBox` | [background](#background) | `null` |
| `StyleBox` | [fill](#fill) | `null` |
| `ProgressBar.FillMode` | [fill_mode](#fill_mode) | `0` |
| `FollowMode` | [follow_mode](#follow_mode) | `0` |
| `bool` | [hide_when_empty](#hide_when_empty) | `false` |
| `bool` | [hide_when_full](#hide_when_full) | `false` |
| `Vector2` | [offset](#offset) | `Vector2(0, -20)` |
| `Vector2` | [size](#size) | `Vector2(32, 4)` |

## Enumerations

### enum FollowMode

- `FOLLOW_MODE_INHERIT` = `0`: the bar inherits the full transform of its parent: it moves, rotates and scales with the unit. This costs nothing per frame.
- `FOLLOW_MODE_POSITION_ONLY` = `1`: the bar follows only the position of its parent and stays upright and unscaled when the unit rotates or scales. The server updates these bars once per frame.
- `FOLLOW_MODE_MAX` = `2`: represents the size of the `FollowMode` enum.

## Property Descriptions

### background
`StyleBox` **background**

The `StyleBox` drawn behind the fill, over the whole bar. If `null`, the `background` theme item of `ProgressBar` is used (project theme first, then the default theme).

### fill
`StyleBox` **fill**

The `StyleBox` drawn for the filled part. Like `ProgressBar`, the fill keeps the minimum size of this `StyleBox` and is not drawn at ratio `0.0`. If `null`, the `fill` theme item of `ProgressBar` is used.

### fill_mode
`ProgressBar.FillMode` **fill_mode** = `0`

The direction in which the bar fills, see `ProgressBar.FillMode`. There is no right-to-left mirroring in world space.

### follow_mode
`FollowMode` **follow_mode** = `0`

How the bar follows its parent's transform.

### hide_when_empty
`bool` **hide_when_empty** = `false`

If `true`, bars with ratio `0.0` are hidden.

### hide_when_full
`bool` **hide_when_full** = `false`

If `true`, bars with ratio `1.0` are hidden, for example health bars of unhurt units.

### offset
`Vector2` **offset** = `Vector2(0, -20)`

The center of the bar in the parent's local space (for example above the unit). It is added to the offset set with `ProgressBarServer.bar_set_offset()`.

### size
`Vector2` **size** = `Vector2(32, 4)`

The size of the bar in pixels, in the parent's local space.
