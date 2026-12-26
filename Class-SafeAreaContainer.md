# SafeAreaContainer

> [!IMPORTANT]
> **CREATED IN:** [0.4.0](Planned-Version-0.4.0)<br>
> **LAST UPDATED IN:** -<br>
> **STATUS:** 🟢 Released<br>
> **FEATURES:** [#962](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/962)

**Inherits:** [Container](https://docs.godotengine.org/en/stable/classes/class_container.html)

A container that keeps its children away from the notch, round corners and system bars of a phone.

**Not to be confused with:**
- [MarginContainer](https://docs.godotengine.org/en/stable/classes/class_margincontainer.html): keeps a fixed distance. Put one inside for 16 pixels on every device.
- `DisplayServer.get_display_safe_area()`: only returns the free part of the screen and moves nothing.

<!-- toc -->
**Contents**

1\. [Responsibility](#responsibility)<br>
2\. [Description](#description)<br>
3\. [Properties](#properties)<br>
4\. [Methods](#methods)<br>
5\. [Enumerations](#enumerations)<br>
&emsp;5.1\. [SafeSide](#safeside)<br>
6\. [What Applies When](#what-applies-when)<br>
7\. [Property Descriptions](#property-descriptions)<br>
&emsp;7.1\. [safe_sides](#safe_sides)<br>
8\. [Method Descriptions](#method-descriptions)<br>
&emsp;8.1\. [get_safe_margin](#get_safe_margin)<br>
9\. [Decisions](#decisions)<br>
10\. [Guides](#guides)
<!-- /toc -->

## Responsibility

- **Does:** gives its children the part of its rectangle that nothing covers.
- **Does not:** choose a layout (that is [ResponsiveContainer](Class-ResponsiveContainer)).
- **Used by:** every screen of a phone game. [ToastView](Class-ToastView) does the same for toasts.
- **Data model:** [#1340](https://github.com/TruelyMostWanted/truelymostwanted-godot-engine/issues/1340), `SafeAreaContainer`

## Description

Put everything the player has to read or tap into it, and leave the background outside.

- **Only what overlaps:** a side moves only as far as the container reaches into the covered strip. A dialog in the middle does not move, and a second container inside the first adds nothing.
- **Children:** each gets the whole free part.
- **New values:** when the window is resized or moved and when the device is turned, also upside down.
- **Not** with rotation and not inside a `ScrollContainer`: the distance would change while scrolling.
- Use it only on the main thread.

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

## What Applies When

| Where | Distance |
|---|---|
| Android, iOS | notch, round corners and visible system bars |
| macOS | the notch, if the window covers it |
| Windows, Linux | 0. A taskbar does not count |
| Web | 0. The browser does not report a notch |
| A window inside the game, a `SubViewport` | always 0 |
| 2D editor, and a game started from it on a computer | the project setting `debug/safe_area/test_margins`, never on a phone or in an exported game |

The setting is a `Vector4i` with the pixels of the window at the left, top, right and bottom. Negative numbers count as 0. The 2D editor shows the strip while the container is selected. [The guide](Responsive-Layouts) tries it step by step.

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

| Question | Decision |
|---|---|
| Why not a part of `ResponsiveContainer`? | Screens without rules need it too. |
| What about a project with its own `class_name SafeAreaContainer`? | It gets an error and has to rename its class. The name stays, because it is the usual word. |
| Why only the overlap? | It works anywhere on the screen, also twice. |
| Why a setting for the test notch, not a property? | A forgotten property would be saved in the scene and reach the players. |

## Guides

- [Responsive layouts](Responsive-Layouts): the examples in GDScript, C# and C++
