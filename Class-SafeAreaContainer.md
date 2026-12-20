# SafeAreaContainer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🔵 Frozen<br>
> **FEATURES:** [#962](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/962)

**Inherits:** [Container](https://docs.godotengine.org/en/stable/classes/class_container.html)

A container that keeps its children away from the notch, round corners and system bars of a phone.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [SafeSide](#safeside)<br>
6\. [Property Descriptions](#property-descriptions)<br>
&emsp;6.1\. [safe_sides](#safe_sides)<br>
7\. [Method Descriptions](#method-descriptions)<br>
&emsp;7.1\. [get_safe_margin](#get_safe_margin)<br>
8\. [Decisions](#decisions)<br>
9\. [Example](#example)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** gives its children the part of its rectangle that nothing covers.
- **Does not:** choose a layout (that is [ResponsiveContainer](Class-ResponsiveContainer)) or add a fixed distance (that is `MarginContainer`).
- **Used by:** every screen of a phone game. [ToastView](Class-ToastView) does the same for toasts.
- **Data model:** [#1340](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1340), `SafeAreaContainer`

## Description

Put everything the player has to read or tap into it, and leave the background outside. The sketches are in the mockup [#1338](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1338).

- **Only what overlaps:** a side moves only as far as the container reaches into the covered strip. A dialog in the middle of the screen does not move. A second container inside the first adds nothing.
- **Children:** each gets the whole free part, like in a `MarginContainer`.
- **New values:** when the window is resized or moved and when the device is turned, also upside down.
- **A window inside the game and a `SubViewport`:** always 0.
- **Use it without rotation** and not inside a `ScrollContainer`, because the distance would change while scrolling.

| Platform | Distance |
|---|---|
| Android, iOS | notch, round corners and visible system bars |
| macOS | the notch, if the window covers it |
| Windows, Linux | 0. A taskbar does not count |
| Web | 0. The browser does not report a notch and keeps a normal page beside it |

Like every control, use it only on the main thread.

**Try it without a phone:** set the project setting `debug/safe_area/test_margins`, a `Vector4i` with the pixels of the window at the left, top, right and bottom. The 2D editor shows the strip while the container is selected. It also counts in a game that you start from the editor on a computer, never on a phone and never in an exported game. Negative numbers count as 0.


## Properties

| Version | Type | Name |
|---|---|---|
| 0.4.0 | `BitField[SafeSide]` | [safe_sides](#safe_sides) = `15` |

## Methods

| Version | Return | Signature |
|---|---|---|
| 0.4.0 | `float` | [get_safe_margin](#get_safe_margin)(side: `Side`) const |

## Enumerations

### SafeSide

| Version | Constant | Value | Description |
|---|---|---|---|
| 0.4.0 | `SAFE_SIDE_LEFT` | 1 | Keep clear of the left edge. |
| 0.4.0 | `SAFE_SIDE_TOP` | 2 | Keep clear of the top edge. |
| 0.4.0 | `SAFE_SIDE_RIGHT` | 4 | Keep clear of the right edge. |
| 0.4.0 | `SAFE_SIDE_BOTTOM` | 8 | Keep clear of the bottom edge. |

## Property Descriptions

### safe_sides
`BitField[SafeSide]` **safe_sides** = `15`
- `void set_safe_sides(value: BitField[SafeSide])`
- `BitField[SafeSide] get_safe_sides()`

The sides that keep clear. All four by default. Left is always the left edge of the screen, also in a language that is read from right to left.

On invalid input: bits that are no side are ignored.

## Method Descriptions

### get_safe_margin
`float` **get_safe_margin**(side: `Side`) const

Returns the distance this container keeps at one side now, in the units of controls. Use it for something that is not a child, such as a drawn line. It is 0 in `_ready()`, because the container has no size yet. Connect `sort_children` to hear a new value.

On invalid input: an unknown side gives an error and returns 0.

```gdscript
var left: float = $Safe.get_safe_margin(SIDE_LEFT)
```

```csharp
float left = GetNode<SafeAreaContainer>(path: "Safe").GetSafeMargin(side: Side.Left);
```

## Decisions

| Question | Decision | Example |
|---|---|---|
| Why not a part of `ResponsiveContainer`? | Screens without rules need it too. One job per class. (decided by the agent, 2026-12-20) | a title picture with one button |
| What about a project with its own `class_name SafeAreaContainer`? | It gets an error and has to rename its class. A few public projects have one. The name stays, because it is the usual word. (decided by the agent, 2026-12-20) | `class_name MySafeArea` |
| Why only the overlap? | It works anywhere on the screen, also twice. (decided by the agent, 2026-12-20) | a dialog in the middle |
| Why no own margin? | `MarginContainer` does that. Put one inside. (decided by the agent, 2026-12-20) | 16 pixels on every device |
| Why a setting for the test notch, not a property? | A forgotten property would be saved in the scene and reach the players. (decided by the agent, 2026-12-20) | `debug/safe_area/test_margins` |

## Example
**GDScript**
```gdscript
@onready var safe: SafeAreaContainer = $Safe

func _ready() -> void:
	# The list may go down to the edge of the screen.
	safe.safe_sides = SafeAreaContainer.SAFE_SIDE_LEFT | SafeAreaContainer.SAFE_SIDE_TOP | SafeAreaContainer.SAFE_SIDE_RIGHT
```

**C#**
```csharp
public override void _Ready()
{
    // The list may go down to the edge of the screen.
    var safe = GetNode<SafeAreaContainer>(path: "Safe");
    safe.SafeSides = SafeAreaContainer.SafeSide.Left | SafeAreaContainer.SafeSide.Top | SafeAreaContainer.SafeSide.Right;
}
```
## Guides

- [Responsive layouts](Responsive-Layouts)
